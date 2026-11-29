# Uniflow without a view

A program without a view, such as a VS Code extension, a browser extension's background worker, a server or a CLI tool, runs on the same loop as a browser app. What comes in is different: commands, settings changes, listeners and requests, and often something waits for an answer. This page covers what holds for any program built this way. [Backseat Driver](https://github.com/BetterThanTomorrow/calva-backseat-driver), a VS Code extension, runs on such a loop, in `src/calva_backseat_driver/event_handler.cljs`. This page describes the parts of such a loop, and has no template of its own. Backseat Driver's loop is MIT licensed, and it is a good one to copy into the project and adapt, with its tests.

## Inputs, and the answer a dispatch gives

Each entry point dispatches actions, and passes what came in as arguments: the request, the new settings, the tab that changed. A listener that an effect registered is an entry point too. Here the subscription it returns is kept as a live object, described below:

```clojure
(defn- subscribe-to-settings
  "Dispatches [:app/ax.settings-changed settings] when a setting changes."
  [dispatch!]
  (live-objects/put! :settings/subscription
                     (.onDidChangeConfiguration
                      vscode/workspace
                      (fn [^js event]
                        (when (.affectsConfiguration event "my-extension")
                          (dispatch! [[:app/ax.settings-changed (read-settings)]]))))))
```

Many inputs wait for an answer: a command returns a value, a request needs its response, and deactivation waits until the program has cleaned up. So `dispatch!` returns a promise of the chain's last awaited result: the result of the last awaited effect, whether it was one of the dispatched actions' effects or one of the deferred actions'. A dispatch with no awaited effect resolves to nil. An action gives the dispatch its answer with an awaited effect that returns its argument:

```clojure
(defn- return
  "Returns `v`. Awaited, it makes `v` the result of the dispatch."
  [_dispatch! v]
  v)

(defn- list-items [state _uf-data]
  {:uf/fxs [[:uf/await :app/fx.return (:todo/items state)]]})
```

An effect that does the work answers the same way, when it is the last one awaited:

```clojure
(defn- handle-request [state _uf-data request]
  {:uf/fxs [[:uf/await :server/fx.handle-request (:server/config state) request]]})

;; The entry point hands the answer on
(fn [request]
  (dispatch! [[:server/ax.handle-request request]]))
```

The loop makes this work by starting the deferred actions' chain from the last awaited result, and resolving the dispatch's promise with the result the chain ends with. Where the answer goes out through a reply function instead, as with a browser extension's message listener, the entry point passes the function as an argument, and an effect calls it: the await-and-respond pattern in [async patterns](async-patterns.md).

A dispatch that fails rejects its promise, and the loop logs the failure, so an entry point that doesn't wait for the answer still has the error in the log.

## uf-data

Without a view, there is no event data to resolve. uf-data holds a few values that change from call to call, such as the time, `{:system/now ms}`. What an action needs beyond that is in the state, such as the settings and what the program found when it started, or comes as an argument.

The program starts the same way. Its activation gathers what the program starts with, such as the settings, what is installed and where its files go, and dispatches it as one argument to the first action, which merges it into the state.

## Action and effect tables

Each domain namespace ends with its tables, which map an action's or an effect's name to the var that handles it. The loop merges the namespaces' tables, and fails on a name that is in two of them.

```clojure
(def actions
  {:todo/ax.add #'add-item
   :todo/ax.save #'save-items})

(def effects
  {:http/fx.post #'post
   :app/fx.return #'return})
```

A handler is a named function: `(handler state uf-data & args)` for an action, and `(effect dispatch! & args)` for an effect, with the arguments destructured in the parameter list.

```clojure
(defn- add-item
  [state {:system/keys [now]} text]
  {:uf/db (update state :todo/items conj {:item/text text :item/created now})})
```

In ClojureScript, the tables hold vars, such as `#'add-item`, so a hot reload or a REPL evaluation of a handler takes effect at the next dispatch. A table of the functions themselves keeps calling the old ones until the table is evaluated again. A var also carries its handler's argument lists, so the loop can check an action or effect vector against them.

## Live objects beside the state

The state holds plain values only, so it prints, compares, and goes into a test or a log as it is. The objects with identity, such as an extension context, disposables, timers, sockets and the promise of a running initialization, are live objects, kept in one map beside the state. Only effects and entry points touch them. The state holds what the program decides on, such as `:server/running? true`, and an effect looks up the object it needs.

```clojure
(defonce ^:private !live-objects (atom {}))

(defn put! [k object]
  (swap! !live-objects assoc k object)
  object)

(defn object [k]
  (get @!live-objects k))

(defn remove! [k]
  (let [found (object k)]
    (swap! !live-objects dissoc k)
    found))
```

## What the program shows of its state

A program without a view still shows its state. A VS Code extension's when-contexts decide which commands are offered, and a browser extension sets its toolbar icon. These are computed from the state by a pure function, and set when a state change gives them other values, the way a browser app draws its view after a state change. The loop calls a hook with the state before and after each dispatch's change, and performs the effects the hook returns, right away and before the dispatch's own effects:

```clojure
(defn when-contexts [{:server/keys [running?]}]
  {:my-extension/server-running? (boolean running?)})

(defn state-effects [old-state new-state]
  (let [contexts (when-contexts new-state)]
    (when (not= contexts (when-contexts old-state))
      [[:vscode/fx.set-contexts contexts]])))
```

## Dispatching later

Three effects dispatch outside the current chain:
- `:uf/fx.dispatch` dispatches actions as a chain of their own, which the current chain doesn't wait for. An activation starts the work that waits for something this way, such as another extension becoming active.
- `:uf/fx.defer-dispatch` dispatches actions after a delay, under a key. A later one with the same key replaces the one waiting, which debounces a save. The timer is a live object, kept under its key.
- `:uf/fx.cancel-deferred-dispatch` drops the dispatch waiting under a key.

## The loop as a function of a system

The loop can take everything it works on in one map, so the program's `dispatch!` is a thin function over it, and a test can run the loop on a state atom and tables of its own:

```clojure
(defn dispatch!
  "Dispatches `action-vectors` through the program's loop. Returns a promise of the
   chain's last awaited result."
  [action-vectors]
  (event-handler/dispatch!+ {:uf/!state db/!app-db
                             :uf/action-table (actions)
                             :uf/effect-table (effects)
                             :uf/dispatch! dispatch!
                             :uf/state-effects when-contexts/state-effects
                             :uf/log! (when js/goog.DEBUG log-dispatch!)}
                            action-vectors))
```

Here `actions` and `effects` merge the namespaces' tables.

## The dispatch log, and checks in a development build

In a development build, the loop keeps a dispatch log: the last dispatches, newest last, each with the actions, the effects, the deferred actions, the state before and after, and the time.

```clojure
{:uf/actions [[:todo/ax.save]]
 :uf/fxs [[:uf/await :http/fx.post "/api/todos" [...]]]
 :uf/dxs [[:todo/ax.save-done :uf/prev-result]]
 :uf/state-before {...}
 :uf/state-after {...}
 :system/now 1795882218708}
```

From the REPL, `(last @!dispatch-log)` shows what the last dispatch did. The state can be long, so print it with a small `*print-length*`.

A development build also has the loop fail at once on mistakes that would otherwise pass quietly: a name that is in no table, a handler result with an unknown key, an action or effect vector with the wrong number of arguments for its handler, and two actions in one batch that both await effects. A release build logs them instead. A dynamic var, such as `*development-build?*` bound from `goog.DEBUG`, says which kind of build it is, and the loop's tests bind it to test both.

## Testing

Handlers are pure, so a unit test calls one with a state and uf-data and checks the map it returns, as the uniflow skill's Testing actions shows. The loop itself is tested by dispatching through a system of the test's own, with made-up tables, and awaiting what the dispatch resolves to.
