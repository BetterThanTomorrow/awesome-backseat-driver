# Async patterns in practice

The starter app ([`templates/uniflow-starter.cljs`](../templates/uniflow-starter.cljs)) demonstrates Uniflow's async machinery: the `execute-effects!` loop processes effects sequentially, awaiting those marked with `:uf/await` and threading results forward via `:uf/prev-result`. The patterns below come from programs built on the loop. The actions and effects are written as `case` branches, with `args` and `dispatch!` in scope, and the effects await with Squint's `js-await`, the older spelling of `await`. How other runtimes await is in the **clojure** skill, in the clojure plugin, under "Awaiting Promises".

## Pattern 1: Await and respond

The simplest async pattern. Await one effect, send its result back to the caller.

```clojure
;; Action: extract state, delegate to async effect, thread result to response
:msg/ax.connect-tab
(let [[send-response tab-id ws-port] args
      icon-state (get-in state [:icon/states tab-id] :disconnected)]
  {:uf/fxs [[:uf/await :repl/fx.connect-tab tab-id ws-port icon-state]
            [:msg/fx.send-response send-response :uf/prev-result]]})

;; Effect: returns a result map (becomes prev-result)
:repl/fx.connect-tab
(let [[tab-id ws-port icon-state] args]
  (try
    (js-await (connect-tab! dispatch! tab-id ws-port icon-state))
    {:success true}
    (catch :default err
      {:success false :error (.-message err)})))

;; Effect: fire-and-forget, sends the result to caller
:msg/fx.send-response
(let [[send-response response-data] args]
  (send-response (clj->js response-data)))
```

Every handler that answers a message works this way: checking a status, evaluating code, reading storage, querying tabs.

## Pattern 2: Gather, then decide

Effect gathers external context. Deferred action receives the gathered data and makes a pure decision.

```clojure
;; Action 1: kick off gathering, schedule decision
:nav/ax.handle-navigation
(let [[tab-id url] args
      history (:connected-tabs/history state)]
  {:uf/fxs [[:icon/fx.update-icon-disconnected tab-id]
            [:uf/await :nav/fx.gather-auto-connect-context tab-id url history]]
   :uf/dxs [[:nav/ax.decide-connection :uf/prev-result]]})

;; Effect: gathers async context into a plain map
:nav/fx.gather-auto-connect-context
(let [[tab-id url history] args
      {:keys [enabled?]} (js-await (get-auto-connect-settings))
      auto-reconnect? (js-await (get-auto-reconnect-setting))
      saved-port (js-await (get-saved-ws-port tab-id))
      in-history? (tab-in-history? history tab-id)
      history-port (when in-history? (get-history-port history tab-id))]
  {:nav/tab-id tab-id, :nav/url url
   :nav/auto-connect-enabled? (boolean enabled?)
   :nav/auto-reconnect-enabled? (boolean auto-reconnect?)
   :nav/in-history? in-history?
   :nav/history-port history-port
   :nav/saved-port saved-port})

;; Action 2: pure decision based on gathered context
:nav/ax.decide-connection
(let [[context] args
      {:nav/keys [tab-id url]} context
      icon-state (get-in state [:icon/states tab-id] :disconnected)
      {:keys [decision port]} (decide-auto-connection context)
      connect-fxs (when (not= decision "none")
                    [[:uf/await :nav/fx.connect tab-id port icon-state]])]
  {:uf/fxs (vec (concat connect-fxs
                        [[:nav/fx.process-navigation tab-id url icon-state]]))})
```

The gather effect returns a **context map** with namespaced keys. The decision action is pure and testable - pass it any context map.

## Pattern 3: A multi-step recipe

Sequential awaited effects that must execute in strict order.

```clojure
;; Action: ordered pipeline of inject-bridge -> wait-ready -> inject-libs -> respond
:msg/ax.inject-libs
(let [[send-response tab-id libs] args
      files (when (seq libs)
              (collect-lib-files [{:script/inject libs}]))]
  (if (seq files)
    {:uf/fxs (-> [[:uf/await :msg/fx.inject-bridge tab-id]
                  [:uf/await :msg/fx.wait-bridge-ready tab-id]]
                 (into (mapv (fn [f] [:uf/await :msg/fx.inject-lib-file tab-id f]) files))
                 (conj [:uf/await :msg/fx.send-response send-response {:success true}]))}
    {:uf/fxs [[:msg/fx.send-response send-response {:success true}]]}))
```

Each step awaits before the next begins. No `:uf/prev-result` needed here because the ordering itself is what matters, not the intermediate values.

## Pattern 4: A shared initialization gate

Deduplicates concurrent initialization. Many callers need the initialization done, it runs once, and calls that come in while it runs wait for the same run. The action stays pure: it decides *whether* to initialize from a marker in the state, and sets the marker at once, so the next call sees it even before the work is done. The effect starts the work, and keeps its promise beside the state, in an atom of its own or with the program's other live objects ([Uniflow without a view](uniflow-without-a-view.md) describes them).

```clojure
;; Action: pure decision based on state
:init/ax.ensure-initialized
(if (:init/started? state)
  ;; Started already: await the same run
  {:uf/fxs [[:uf/await :init/fx.await-initialized]]}
  ;; First call: mark it started, then start it
  {:uf/db (assoc state :init/started? true)
   :uf/fxs [[:uf/await :init/fx.initialize]]})

;; Action: let the next call try again after a failure
:init/ax.initialization-failed
{:uf/db (dissoc state :init/started?)}

;; Effect: starts the work, and keeps its promise beside the state
:init/fx.initialize
(reset! !init-promise
        (-> (do-init!)
            (.catch (fn [err]
                      (dispatch! [[:init/ax.initialization-failed]])
                      (throw err)))))

;; Effect: awaits the promise kept beside the state
:init/fx.await-initialized
@!init-promise
```

Every caller awaits `(dispatch! [[:init/ax.ensure-initialized]])`, and only the first one starts the work. The promise can't travel from the effect to a deferred action through `:uf/prev-result`: an awaited effect's result is what its promise resolves to, so the action would get the resolved value, after the work is done, and calls in the meantime would start the work again.

## What effects return

Awaited effects return values that become `:uf/prev-result`:
- **Result envelopes**: `{:success true}` or `{:success false :error "msg"}`
- **Context maps**: `{:nav/tab-id 1 :nav/url "..." :nav/auto-connect-enabled? true ...}`
- **Resolved values**: whatever the awaited promise yields
- **nil**: fine when no downstream step needs the result

Where `:uf/prev-result` is replaced, in later effects and in deferred actions, is in the uniflow skill's SKILL.md, under "Awaiting and `:uf/prev-result`".
