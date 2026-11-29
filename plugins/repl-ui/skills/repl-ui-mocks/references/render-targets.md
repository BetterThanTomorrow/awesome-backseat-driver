# Render targets for live mocks

How a live mock reaches the screen, per UI library. Wired into the app, the dev namespace has `install!` and `uninstall!`. In a separate render root, it has `show!` and `hide!`.

## Replicant

The **replicant** skill, in the replicant plugin, has Replicant itself: views, rendering, keys, and event handlers written as data or as functions. This section has what a mock does with it.

Replicant apps render from app state, and the app's render function calls the namespaced view functions each time it runs. In a dev build a redefinition therefore shows on the next render.

A wired-in mock writes its event handlers as data, the way the app's views do. They reach the dispatch function the app registered with `replicant.dom/set-dispatch!`, so the mock's view state and any real actions go through the app's own actions. In a Uniflow app, those are the loop's actions, which the **uniflow** skill, in the uniflow plugin, describes. A mock in a separate root writes its handlers as functions, which Replicant calls with the event, and stays out of the app's loop.

### Wired into the app

Probe: wrap the original view with a visible marker, open the view with the app's real button, read the text, restore.

```clojure
(let [original orders/orders-panel]
  (set! orders/orders-panel (fn [props] [:div [:p "probe"] (original props)]))
  (.click (js/document.querySelector "[data-open-orders]"))
  (let [text (some-> (js/document.querySelector ".orders-panel") .-innerText)]
    (set! orders/orders-panel original)
    text))
```

When the text is not there yet, the app has not rendered since the click. Read it in a second evaluation.

Skeleton of a saved mock:

```clojure
(ns my-app.repl.orders-panel-mock
  "Mock of a grouped orders panel, wired into the app: redefines the panel's
   view and props functions so the app draws the mock in the real place."
  (:require [my-app.i18n :refer [tr]]
            [my-app.props :as props]
            [my-app.store :as store]
            [my-app.ui.orders :as orders]
            [my-app.ui.shared :as shared]))

(defonce ^:private original-view orders/orders-panel)
(defonce ^:private original-props props/orders-panel-props)

(defn- mock-props
  "The real props, plus the loaded orders grouped by status and the mock's tab."
  [state]
  (assoc (original-props state)
         :mock/groups (group-by :status (vals (:orders state)))
         :mock/tab (get-in state [:orders-panel :mock-tab] :open)))

(defn- tab [{current :mock/tab} tab-id label]
  [:li {:class (when (= tab-id current) "is-active")}
   [:a {:on {:click [[:state/assoc-in [:orders-panel :mock-tab] tab-id]]}} label]])

(defn- mock-panel [{:mock/keys [groups] current :mock/tab :as panel-props}]
  [:div.box
   [:div.tabs
    [:ul
     (tab panel-props :open (tr :orders/open))
     (tab panel-props :closed (tr :orders/closed))]]
   (for [order (get groups current)]
     (shared/order-row order))
   [:p.is-size-7 "Mock · data from the loaded orders"]])

(defn- mock? [^js f]
  (true? (some-> f .-ordersMock)))

(defn- mark [^js f]
  (set! (.-ordersMock f) true)
  f)

(defn install! []
  (when-not (mock? orders/orders-panel)
    (set! original-view orders/orders-panel))
  (when-not (mock? props/orders-panel-props)
    (set! original-props props/orders-panel-props))
  (set! orders/orders-panel (mark (fn [panel-props] (mock-panel panel-props))))
  (set! props/orders-panel-props (mark (fn [state] (mock-props state)))))

(defn uninstall! []
  (set! orders/orders-panel original-view)
  (set! props/orders-panel-props original-props)
  (swap! store/app-state update :orders-panel dissoc :mock-tab))

(comment
  (install!)
  (uninstall!)
  :rcf)
```

The wrappers call `mock-panel` and `mock-props` through their vars, so re-evaluating those in the REPL shows on the next render without another `install!`.

`:state/assoc-in` stands for whatever action the app has for setting UI state, such as Uniflow's `:db/ax.assoc` with a key of the mock's own. The props function is where the mock gets data the real props do not carry, and where it reads its own view state back. When the real props builder already passes the whole state map for that view along, the extra key arrives without help.

### Separate render root

The mock gets an element of its own. `replicant.dom/render` draws into it beside the app's own render root, and draws it again when called with new hiccup. `replicant.dom/unmount` clears it, and `hide!` then removes the element.

Probe:

```clojure
(require '[replicant.dom :as rd])

(let [el (doto (js/document.createElement "div")
           (set! -id "mock-probe")
           (->> (.appendChild js/document.body)))]
  (letfn [(show! [n]
            (rd/render el [:button#mock-probe-btn
                           {:on {:click (fn [_] (show! (inc n)))}}
                           (str "n=" n)]))]
    (show! 0))
  (.click (js/document.getElementById "mock-probe-btn"))
  (let [text (.-textContent el)]
    (rd/unmount el)
    (.remove el)
    text))
;; => "n=1"
```

Skeleton of a saved mock:

```clojure
(ns my-app.repl.orders-mock
  "Mock of a grouped orders panel. Reads the loaded orders and renders into
   its own overlay, outside the app state."
  (:require [my-app.store :as store]
            [my-app.ui.shared :as shared]
            [my-app.i18n :refer [tr]]
            [replicant.dom :as rd]))

(declare show! hide!)

(defn- order-groups
  "Orders grouped by status, newest first."
  [state]
  (->> (vals (:orders state))
       (sort-by :created-at >)
       (group-by :status)))

(defn- tab [view-state tab-id label]
  [:li {:class (when (= tab-id (:tab view-state)) "is-active")}
   [:a {:on {:click (fn [_] (show! (assoc view-state :tab tab-id)))}} label]])

(defn- mock-panel [state view-state]
  [:div.modal.is-active {:style {:z-index "10000"}}
   [:div.modal-background {:on {:click (fn [_] (hide!))}}]
   [:div.modal-card
    [:header.modal-card-head
     [:div.tabs [:ul
                 (tab view-state :open (tr :orders/open))
                 (tab view-state :closed (tr :orders/closed))]]]
    [:section.modal-card-body
     (for [order (get (order-groups state) (:tab view-state))]
       (shared/order-row order))]
    [:footer.modal-card-foot
     [:span.is-size-7 "Mock · data from the loaded orders"]
     [:button.button {:title "Mock: does nothing"} (tr :orders/archive)]]]])

(def ^:private mount-id "orders-mock")

(defn hide! []
  (when-let [el (js/document.getElementById mount-id)]
    (rd/unmount el)
    (.remove el)))

(defn show!
  ([] (show! {:tab :open}))
  ([view-state]
   (let [el (or (js/document.getElementById mount-id)
                (doto (js/document.createElement "div")
                  (set! -id mount-id)
                  (->> (.appendChild js/document.body))))]
     (rd/render el (mock-panel @store/app-state view-state)))))

(comment
  (show!)
  (show! {:tab :closed})
  (hide!)
  :rcf)
```

Pick a z-index above the app's own modals. Look up what they use.

## Reagent and re-frame

### Wired into the app

A parent's hiccup `[orders/orders-panel props]` looks the function up when the parent renders, and Reagent re-renders when the ratoms a component reads change. So after a redefinition, bring the view up through the app (open it, or change state it reads), and check it with the probe before building on it.

With re-frame, the mock's view state goes through the app's events. For data the real subscriptions do not give, register an extra subscription from the dev namespace and read it in the redefined view. A registration with an id that already exists replaces the earlier one, and re-frame logs that in the console.

### Separate render root

With React 18 and Reagent 1.2 or later:

```clojure
(require '[reagent.dom.client :as rdc])

(defonce root (rdc/create-root (doto (js/document.createElement "div")
                                 (->> (.appendChild js/document.body)))))
(rdc/render root [mock-panel view-state])
(rdc/unmount root)
```

With older Reagent: `(reagent.dom/render [mock-panel view-state] el)` and `(reagent.dom/unmount-component-at-node el)`.

The `defonce` root is mock plumbing, not app state. Keep the view-state as an argument and re-render with a new one. Read app data inside the mock's render functions with `@(re-frame.core/subscribe [...])`. Mock handlers in a separate root never `dispatch`.

## Other React wrappers (UIx, Helix)

Wired in, redefine the component function the parent renders and bring the view up through the app. In a separate root, create a React root on your node with `react-dom/client`'s `createRoot`, render the mock component into it, and call `.unmount` on the root in `hide!`.

## Scittle pages

A Scittle REPL (for example through Epupp) reaches the page the same way browser ClojureScript does. Both modes work with whichever library the page loads. Save the mock where the page's scripts are kept.

## Joyride

The running app is VS Code. Wired in, redefine the function a Joyride script calls to build its UI (SCI picks up the new definition on the next call). Separately, a webview panel can show HTML rendered from hiccup. Dispose of everything the mock created in `uninstall!` or `hide!`.

## Server-rendered and JVM apps

Wired in, `alter-var-root` the view function the page handler calls, then reload the page. That works when the code is not direct-linked and the handler reaches the function through its var, as is common in dev setups. Separately, render the mock's hiccup at a dev-only route registered from the REPL or a dev namespace, so production routing stays as it is.
