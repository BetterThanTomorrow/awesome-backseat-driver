# Keys and life-cycle hooks

How Replicant matches the elements of one render with the last one's, and what that means for keys, form fields and life-cycle hooks. The moved-element bug in releases before 2026.11.1, and its workaround, are in the replicant skill's `SKILL.md`. Replicant's guide has [Keys](https://replicant.fun/keys/), [Explicit nils](https://replicant.fun/nil/) and [Life-cycle hooks](https://replicant.fun/life-cycle-hooks/).

## What Replicant reuses

When Replicant renders an element's children again, it reuses the element in the same place with the same tag and the same key, or both without a key, and changes it into what the new hiccup says. So children with different tags need no keys, and neither do children that never move. Keys matter for siblings with the same tag that move, or come and go, when they have life-cycle hooks, transitions, or state in the DOM, such as an input's value, focus, a scroll position or `contenteditable` content. The guide advises against adding keys where none of that applies.

Without keys, a reorder of `[:li "Banana"] [:li "Apple"]` replaces the text of both items. With `{:replicant/key name}` on each, Replicant moves one element.

- A key identifies an element among its siblings with the same tag, and can be any value: an id, a string, `[:input "name"]`.
- A changed key makes a new element. Replicant removes the old one, with its unmount hooks, and creates a new one, with its mount hooks. That is also how to start an element over on purpose, such as an input when the record it edits changes:

  ```clojure
  (defn editor [{:keys [record-id draft]}]
    [:form
     [:input {:replicant/key record-id :default-value draft}]])
  ```

  With the same `record-id`, a render with another `draft` changes the input's attribute. With another `record-id`, the input is a new one, starting from the new draft.
- A `nil` in the place of a child that isn't there keeps its siblings in place. `(when user [:p ...])` returns `nil`, and Replicant sees the paragraph after it as the same element as before, and inserts the new one. Code that drops the `nil`s, such as `(remove nil? ...)` or `keep`, shifts the siblings, so Replicant changes the text of the ones after it, and creates one at the end.
- Keep the attribute map in place, and make its content conditional: `[:div (cond-> {} open? (assoc :class "open")) ...]`, not `[:div (when open? {:class "open"}) ...]`. A map that comes and goes is a `nil` child in the renders without it, which makes it harder for Replicant to match the children. The development build warns about it.

## Form fields

`:value`, `:checked` and `:selected` control a field. Replicant compares the new hiccup with the hiccup it rendered last, not with the field, so when the human has typed in it, rendering the same `:value` again leaves what they typed. A controlled field needs an `:input` handler that puts the value in the state, so the next render carries it. `:default-value`, `:default-checked` and `:default-selected` set where an uncontrolled field starts, and a changed key starts it over.

An element with `:contenteditable` gets its children cleared and created again each time it is rendered with changes, since the human may have edited them.

## Life-cycle hooks

| Hook | Called |
|---|---|
| `:replicant/on-mount` | After the element is added to the DOM |
| `:replicant/on-update` | After the element, or something in it, changed, or after it moved |
| `:replicant/on-unmount` | When the element is removed from the DOM |
| `:replicant/on-render` | At all three |

Hooks are called after Replicant has changed the DOM. A hook is a function or data.

A function is called with one map:

| Key | Value |
|---|---|
| `:replicant/trigger` | `:replicant.trigger/life-cycle` |
| `:replicant/life-cycle` | `:replicant.life-cycle/mount`, `:replicant.life-cycle/update` or `:replicant.life-cycle/unmount` |
| `:replicant/node` | The element |
| `:replicant/details` | On an update, what happened: `:replicant/updated-attrs`, `:replicant/updated-children`, or `:replicant/move-node` |
| `:replicant/remember`, `:replicant/memory` | The element's memory, below |
| `:replicant/dispatch` | The function registered with `replicant.dom/set-dispatch!` |

Data, such as `[[:chart/ax.draw points]]`, goes to the dispatch function with that map as the dispatch data, the way a data event handler's does, and needs the dispatch function registered before the first render.

### When hooks fire

- **A function made in the view fires at every render.** A function literal, or a `partial`, written in the view is a new function each render, and a new function is a changed attribute. So its `on-render` or `on-update` runs at every render, with `[:replicant/updated-attrs]`, even when nothing else changed. A data hook, or a function defined outside the view and named in it, fires on an update only when the element changed or moved.
- **A hook on a container fires for changes inside it.** An `on-update` on `[:section [:ul ...]]` runs when an item is added, with `[:replicant/updated-children]`.
- **A keyed element that moves gets an update.** Each moved element's hook runs with `[:replicant/move-node]`.
- **A render from inside a hook waits.** A hook that changes the state at once, so that the app renders while Replicant is still rendering, gets that render put off: Replicant renders the latest hiccup on the next animation frame, and the development build warns `Triggered a render while rendering`. Measuring the DOM and storing what was found in the state is the usual case. Store only what the view needs, since each stored change is another render.
- **Mounting attributes delay the hooks.** When a render adds an element with `:replicant/mounting`, Replicant sets the element's real attributes, and calls that render's hooks, two animation frames later, so a CSS transition has its start.

### Memory

A hook can keep a value with its element: it calls `:replicant/remember` with the value, and the element's next hooks get it as `:replicant/memory`. A mount hook gets no memory. This is for an object a library builds on mount, such as a map or a chart, which the update hooks change and the unmount hook takes down. `replicant.dom/recall` returns an element's value outside the hooks. Replicant keeps the values by element in a `WeakMap`, so a value goes away with its element.

### Mounting and unmounting

`:replicant/mounting` is an attribute map merged into the element's attributes when it is added, and replaced with the real ones two frames later. `:replicant/unmounting` is merged in when the element is removed, and the element stays in the DOM until its transitions have ended. Both are for CSS transitions. The guide's [Hiccup](https://replicant.fun/hiccup/) page has an example.
