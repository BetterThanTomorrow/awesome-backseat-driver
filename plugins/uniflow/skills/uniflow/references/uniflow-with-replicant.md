# Uniflow with Replicant

A browser app that renders with [Replicant](https://codeberg.org/cjohansen/replicant) draws its state with a view, and writes its event handlers as action vectors. Replicant hands each one to a dispatch function the app registers, together with data about what happened, and that function hands both to the loop. This page covers that wiring, the enrichment that turns Replicant's data into plain values, and the starter app. For views themselves, with keys, life-cycle hooks and view tests, load the **replicant** skill, in the replicant plugin.

## Replicant's dispatch data

`replicant.dom/set-dispatch!` registers one function for every event handler and life-cycle hook written as data. Replicant calls it with two arguments: the dispatch data, a map Replicant builds, and the handler data, the vector written in the view.

```clojure
[:button {:on {:click [[:todo/ax.submit [:db/get :ui/draft]]]}} "Add"]
;; A click calls the dispatch function with
;; {:replicant/trigger :replicant.trigger/dom-event
;;  :replicant/dom-event <the click event>
;;  :replicant/node <the event's target element>
;;  ...}
;; and [[:todo/ax.submit [:db/get :ui/draft]]]
```

For a DOM event, the dispatch data holds:

| Key | Value |
|---|---|
| `:replicant/trigger` | `:replicant.trigger/dom-event` |
| `:replicant/dom-event` | The JS event |
| `:replicant/node` | The event's target element. For a click on an icon inside a button, that is the icon. The element the handler sits on is the event's `currentTarget`, which the browser clears once the event has been handled, so read it during the dispatch |
| `:replicant/dispatch` | The function registered with `set-dispatch!`, from Replicant 2025.12.1 |
| `:replicant/js-event` | The JS event again, kept for older code |

For a life-cycle hook, such as `:replicant/on-mount`, `:replicant/trigger` is `:replicant.trigger/life-cycle`, `:replicant/life-cycle` says which (`:replicant.life-cycle/mount`, `update` or `unmount`), and `:replicant/node` is the element itself. The replicant skill has the rest of the hook's data.

## Wiring Replicant's dispatch into the loop

The app's dispatch function takes the dispatch data and the actions, and dispatches the actions with the dispatch data beside them:

```clojure
(defn event-handler
  "Replicant dispatch entry point."
  [replicant-data actions]
  (dispatch! actions replicant-data))

(defn init! []
  (r-dom/set-dispatch! event-handler)
  (add-watch !state ::render
             (fn [_ _ old new]
               (when (not= old new) (render!))))
  (render!))
```

The loop puts the dispatch data in uf-data, as `:uf/replicant-data`, next to `:system/now` and `:uf/uuid`. Effects and deferred actions dispatch through a function that passes the same dispatch data on. A dispatch from outside the loop, such as the app's initialization or the REPL, has none. The view is rendered again from the state each time the state changes, through a watch on the state atom.

## The `:event/*` and `:dom/*` enrichment

The placeholders that Replicant's data resolves:

| Placeholder | Resolves to |
|---|---|
| `:event/event` | A shallow map of the JS event: `:type`, `:key`, `:target.value`, `:clientX`, `:clientY` |
| `:event/target.value` | The input's value |
| `:event/clientX` | An event property, by dot path |
| `:dom/node` | `:replicant/node`: the event's target, or a hook's element |
| `[:dom/element-by-id "id"]` | `js/document.getElementById` |

Enrichment goes in two phases: first the state, `[:db/get :key]`, then Replicant's dispatch data. The starter app does both before its action handler looks at the action:

```clojure
(defn- enrich-from-replicant-data [{:replicant/keys [dom-event node]} actions]
  (walk/postwalk
   (fn [x]
     (cond
       (keyword? x)
       (cond
         (= :event/event x) (shallow-event-map dom-event)
         (= :event/target.value x) (some-> dom-event .-target .-value)
         (= :dom/node x) node
         (= "event" (namespace x)) (js-get-in dom-event (str/split (name x) #"\."))
         :else x)
       (and (vector? x) (= :dom/element-by-id (first x)))
       (js/document.getElementById (second x))
       :else x))
   actions))

(defn- enrich-action [state replicant-data action]
  (->> action
       (enrich-from-state state)
       (enrich-from-replicant-data replicant-data)))
```

The view writes:

```clojure
{:on {:input [[:db/ax.assoc :ui/draft :event/target.value]]}}
```

and the action handler gets:

```clojure
[:db/ax.assoc :ui/draft "user-typed-value"]
```

The handler gets data, with no event object in it, so it can be tested with plain values. A DOM node from `:dom/node` or `[:dom/element-by-id ...]` is the exception. The view writes `[[:ui/ax.focus :dom/node]]`, the action gets the node, and passes it on to an effect, `{:uf/fxs [[:dom/fx.focus node]]}`, keeping it out of the state. The starter fills in placeholders only in the action vectors the view writes, so an effect vector gets the node itself, never `:dom/node`.

## The starter app

[`templates/uniflow-starter.cljs`](../templates/uniflow-starter.cljs) is a complete, minimal Uniflow app with Replicant, in Squint. It has the enrichment, the actions, the effects, the async helpers, the loop, a view, and the initialization. Copy it into the project and adapt it. It awaits with Squint's `js-await`, the older spelling of `await`. How other runtimes await is in the **clojure** skill, in the clojure plugin, under "Awaiting Promises". It keeps everything in one namespace for brevity, and a real app splits it as the uniflow skill's Code organization says.

The starter's `handle-action` enriches the action itself, reading the dispatch data from `:uf/replicant-data` in uf-data. A test of one of its actions passes the dispatch data it needs there, or none.

[Replicant TodoMVC](https://github.com/anteoas/replicant-todomvc) is a whole app built this way, with routing.
