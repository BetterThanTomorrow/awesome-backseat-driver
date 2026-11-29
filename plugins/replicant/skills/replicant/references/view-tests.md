# View tests

A view is a pure function of state, and its event handlers and data hooks are action vectors in the hiccup it returns. So a view test is a plain `clojure.test` test. It calls the view with a state, selects elements in the hiccup, and checks what they show and the actions they carry. Running those actions through the app's action handler checks the next state and the effects it declares, and calling the view with the next state checks what the human sees after the event. No browser, and no DOM.

## lookup

[lookup](https://codeberg.org/cjohansen/lookup), `no.cjohansen/lookup` on Clojars, finds elements in hiccup with CSS selectors:

| Function | Returns |
|---|---|
| `(lookup/select selector hiccup)` | The elements that match, such as `'li`, `'[ul.todo-list > li]`, `'[li.done label]` or `"input[type=checkbox]"` |
| `(lookup/select-one selector hiccup)` | The first element that matches |
| `(lookup/attrs element)` | The element's attribute map, with `:on` and the `:replicant/*` keys |
| `(lookup/children element)` | The element's children |
| `(lookup/text hiccup)` | The text of an element, or of a list of elements |

A class set with `:class` matches a selector the same way as one in the tag. lookup's README has the selectors it supports, `normalize-hiccup` and the `:contains` selector.

## A view test

A view, and an app whose actions are handled by `handle-actions`, returning the next state as `:uf/db` the way the **uniflow** skill's loop does:

```clojure
(ns my-app.views
  "The todo list's views.")

(defn todo-item [{:item/keys [id title done?]}]
  [:li {:replicant/key id
        :class (when done? "done")}
   [:input.toggle {:type "checkbox"
                   :checked done?
                   :on {:change [[:todo/ax.toggle id]]}}]
   [:label title]])

(defn todo-list [{:todo/keys [items]}]
  [:ul.todo-list
   (for [item items]
     (todo-item item))])
```

The test selects the toggle's actions, runs them, and reads the next view:

```clojure
(ns my-app.views-test
  (:require [clojure.test :refer [deftest is]]
            [lookup.core :as lookup]
            [my-app.actions :as actions]
            [my-app.views :as views]))

(defn- actions-at
  "The actions under `path` in the attributes of the elements that match `selector`."
  [selector path hiccup]
  (->> (lookup/select selector hiccup)
       (keep #(get-in (lookup/attrs %) path))
       (reduce into [])))

(deftest toggling-an-item
  (let [state {:todo/items [{:item/id "1" :item/title "Buy milk" :item/done? false}]}
        actions (actions-at '[li input.toggle] [:on :change] (views/todo-list state))
        {next-state :uf/db} (actions/handle-actions state {:system/now 1000} actions)]
    (is (= [[:todo/ax.toggle "1"]] actions))
    (is (= ["Buy milk"]
           (map lookup/text (lookup/select '[li.done label] (views/todo-list next-state)))))))
```

## Notes

- Views, actions and their tests written in `.cljc` files run on the JVM and in Babashka as well as in ClojureScript, so the tests run in the REPL and in a JVM or Babashka test runner, without a JS toolchain.
- An action with a placeholder, such as `[:db/ax.assoc :ui/draft :event/target.value]`, is checked the way the view wrote it. What the placeholder resolves to comes from the loop's enrichment, and the action itself is tested with the value it resolves to, as the **uniflow** skill's action tests are.
- A data life-cycle hook is tested the same way, with the actions under `[:replicant/on-mount]` and the others. Where an action reads the element, pass a stand-in for it in the dispatch data, such as a keyword, the way the loop would pass the element.
- `replicant.string/render` returns the HTML a view draws, in any runtime, to read or to compare. It leaves out event handlers, keys and life-cycle hooks.
- [Replicant TodoMVC](https://github.com/anteoas/replicant-todomvc) has view tests built this way, in `test/todomvc/*_view_test.cljc`, with selection helpers in `test/test_util.cljc`. Its `bb run-tests-jvm` runs them on the JVM. It predates the loop's current keys, so its actions return `:new-state` and `:effects`, where the **uniflow** skill's return `:uf/db`, `:uf/fxs` and `:uf/dxs`.
