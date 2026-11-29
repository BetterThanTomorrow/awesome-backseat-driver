---
name: repl-ui-mocks
description: 'Builds a live mock of proposed UI: view code written in the REPL that the running app draws, fed by the data the app has loaded, and saved as a dev namespace the human can bring up again, screenshot and share. By default the mock is wired into the app by redefining the real view (and props) functions; a separate render root is the alternative. A finished mock can be packaged as a page that opens from disk, zipped and sent to people who cannot run the app. Use when: someone asks what a screen, modal, tab, panel or redesign would look like, asks to mock, sketch, prototype or preview UI, or wants something to screenshot or send to others, in a Clojure, ClojureScript, Scittle, Squint or Joyride project with a connected REPL, whether it renders with Replicant, Reagent, re-frame or something else. Preferred over static mocks (canvas, images, hardcoded HTML) unless the human asks for those.'
---

# REPL UI mocks

When someone asks "what would this look like?", show them in the app they already use. A live mock is view code you develop in the REPL and the running app draws. It reads whatever the app has loaded and reuses the app's own views, labels and styles, so it looks native and costs little code. The human sees the idea in context with real data, takes screenshots, and shares them. Nothing in the app's source changes.

Build a static mock (canvas, image, hand-written HTML) only when the human asks for one, or when there is no running app to render into.

This skill stands on the **clojure** skill, in the clojure plugin, for REPL-first work, and on the **backseat-driver** skill, which comes with Backseat Driver, for evaluating in the running app. **repl-ui-coexploration**, in this plugin, annotates the UI that exists today. This skill shows UI that does not exist yet. A project skill may add where mock namespaces live and which app pieces to reuse.

## Where the live mock lives

**Wired into the app (default).** Redefine the view function the app's render calls, and, when the view needs more data, the props or view-model function that feeds it. The app's own render loop then draws the mock in the real place. The real button opens it, clicks go through the app's own actions and dispatch, and real actions can work. When the app runs on a Uniflow loop, the **uniflow** skill, in the uniflow plugin, says how its actions are written and dispatched. In ClojureScript, `set!` the namespaced function or re-evaluate its `defn` in its own namespace. In Clojure, `alter-var-root` or re-`def` it. This works in dev builds, where calls look the function up each time; direct-linked or advanced-compiled code keeps the original.

The dev namespace keeps the originals and has an `install!` and an `uninstall!`. Mark the functions `install!` puts in place (a property on the function works), and let `install!` take the current function as the original only when it is not marked. Running `install!` again then never captures the mock, and after a source save it picks up the fresh original. Three things to say plainly to the human:

- Saving the real source file restores the original, because the watcher reloads that namespace. Run `install!` again.
- While installed, the mock replaces the current view.
- The mock's view state (tab, selection) lives where the app keeps that kind of state, set through the app's own actions. That writes to app state. Check the project's rules (REPL dev helpers are often allowed to), say that it happens, and remove the extra keys in `uninstall!`.

**Separate render root (when it fits).** Render into a node of your own, outside the app's root. Use it when the UI has no home in the app yet, when you want it side by side with the current view, or when it must not disturb what the user is doing. The mock's view state is then a plain map passed to `show!`. Its event handlers are functions that call `show!` again. `hide!` unmounts and removes the node. This mode leaves app state alone.

**Both from one namespace.** The view code can serve both modes. Put a `:wired?` flag in the view state and send clicks through two small functions. `view-action` returns data actions that set the mock's keys in app state when wired, and a function that calls `show!` with the updated view state otherwise. `close-action` returns the app's own close action when wired, and a function that calls `hide!` otherwise.

**A mock that spans several views.** Redefine the props or view-model function for the whole screen. Call the original and add keys to its output for every view the mock touches, so the derivations run once and the views agree. Then redefine the views one by one. Each draws the original and changes the hiccup it returns, or composes the original's own pieces. The same item can then show up in several views with the same number, mark or state.

Library mechanics for both, with skeletons: [references/render-targets.md](references/render-targets.md).

## What the mock keeps to

- **Live data.** The mock reads the app's state for whatever is currently loaded. To see another case, the human loads it in the app. Hardcoded data only shows the cases you thought of.
- **View code only.** Small pure functions derive what the view needs from live state. Everything else is the app's: view functions, props or view-model builders, the translation function, CSS classes, icons.
- **Easy to take away.** `uninstall!` or `hide!` leaves the app as it was, including any state keys the mock added. No new app atoms.
- **Honest affordances.** Buttons the mock cannot carry out say so (`:title "Mock: does nothing"`). A small caption names the source, e.g. "Mock · data from the loaded order".
- **Nothing persists.** A mock that changes app state, or reshapes the loaded data, replaces the app's save with a toast that says it is a mock. Then the changed state never reaches a database. Tell the human to reload the data before saving anything for real.

## Mocks to send

When the people who should try a mock can't run the app, package it: a folder, and a zip of it, that opens in a browser from disk and runs the mock on a snapshot of real data. Develop it live first. [references/packaged-mocks.md](references/packaged-mocks.md) covers what a folder holds, the release build, the page namespace, cleaning the data for its recipients, and a headless check of every folder.

## Workflow

```
- [ ] 1. Orient: find the view, props builder, translation fn and state the mock will reuse
- [ ] 2. Pick where the mock lives, and probe it with a throwaway
- [ ] 3. Derive view data from live state, REPL-tested
- [ ] 4. Build the view in the REPL, verify by reading and clicking
- [ ] 5. Save as a dev namespace, reload, re-verify
- [ ] 6. Hand over: how to bring it up, the caveats, and what the mock revealed
```

**1. Orient.** Find the function the app's render calls for the screen the mock redesigns, and the props function that feeds it. Read live state rather than trusting docs: `(sort (keys @app-state))`, then sample one entry of each key you need.

**2. Probe.** Check the mechanics before building the whole view. Wired in: redefine the view with a wrapper that puts a visible marker around the original, open it with the app's real button (`.click` from the REPL), read the text back, restore. Separate root: render a button whose handler re-renders with a counter, click it, read the text, unmount and remove the node.

**3. Derive.** Write small pure functions from app state to view data and run each against the live state. When a value surprises you, check it against the raw data before you build on it or call it a bug. A jump that looks wrong is often what the data says. When a derivation guesses (the data does not say it outright), write that in its docstring.

**4. Build the view.** Evaluate the `ns` form with its requires first, then the derivations, then the view functions, then `install!`/`uninstall!` or `show!`/`hide!`. Bring it up, then verify with the REPL: read `.-innerText` of the view's element, click inside it with `.click` on a selector, read again. You check structure and text; the human looks at it and screenshots.

**5. Save.** Put the namespace in the project's dev source path, somewhere on the REPL classpath that no build entry point requires. End the file with a `(comment ...)` block with the calls that bring the mock up and take it away, unqualified, e.g. `(install!)` and `(uninstall!)`. The human evaluates them in the file's own namespace after loading the file, so the block needs no require and no alias. Edit the file structurally, as the **clojure** skill says. Then, from a namespace of your own, `require` it with `:reload` and an alias and bring it up again, so the version you hand over is the saved one. With shadow-cljs, the **shadow-cljs** skill, in the shadow-cljs plugin, says why that namespace isn't `cljs.user`. Dev files are usually off the test path, so check editor diagnostics after saving.

**6. Hand over.** Tell the human how to bring the mock up and take it away, and, when it is wired in, the three caveats above. Leave it up when they are about to look. Report what the mock revealed: data the client does not have, values the derivations had to guess, labels with no translation. Those findings are often worth as much as the picture.

## Gotchas

- A `def` that calls the translation function, or reads state, runs once at load. Put it in a function.
- Handlers that call functions defined further down need a `declare` near the top.
- Hiccup built with `for` is lazy, so errors surface during render, far from their cause. While building, call the view yourself first: `(try (pr-str (mock-view props)) (catch :default e (.-stack e)))`. With Replicant before 2026.11.1, the render only logs such an exception to the browser console, and the **replicant** skill, in the replicant plugin, says what to do then.
- In ClojureScript a DOM `NodeList` is not countable. Use `.-length`.
- A missing translation key may come back as a marker string (for example `"{Missing key ...}"`) rather than `nil`. Check what the translation function returns and fall back to a humanized keyword.
- Nested REPL results that print `#` or `...` are cut by `*print-level*` / `*print-length*`. Bind them to `nil` when reading data.
- Keep REPL-evaluated code bracket-balanced. A long view form is easier to evaluate one `defn` at a time.
- `install!` puts the mock's function objects in place. After reloading the mock's own namespace, run `install!` again, or the app keeps calling the functions from before the reload.
- In ClojureScript, `set!` replaces a private function from another namespace without a compiler warning. clj-kondo reports a direct reference as `:private-call`, so annotate that form with `#_{:clj-kondo/ignore [:private-call]}`. A call through the var, `(#'other.ns/f ...)`, needs no annotation.
- A handler that must compute its actions from the event (a drop position, a pointer offset) is a function. Have it dispatch through the app's own dispatch function or action registry, so state still changes the app's way.
- For reordering that feels solid, slide the other rows aside with transforms while a row is dragged over its own list, land the drop where the gap shows, and dispatch the new order once, on drop. When the app already drags those rows (to other targets), build the reorder on the app's own drag, so each row has one drag system; two look like two ideas. These make it steady:
  - Start the reorder at the row's drag start, after the app's own drag start handler, and measure the list's rows once, then.
  - During the drag, listen for dragover and drop on the document, in the capture phase, and decide by the pointer's position: inside the list's box, plus one row's height above and below, it is a reorder. A decision based on the element under the pointer flickers as rows slide under it, and drops land on gaps. A drop inside is handled and stopped; every other drop stays the app's.
  - Move a row together with the rows that belong to it, such as a message row under it.
  - Hide the dragged row one tick after drag start (once the browser has taken its drag image), and only while that drag is still on.
  - A transform does not move a collapsed table border, so leave a row's own border out while it can be dragged.
  - Keep the gesture's state in a volatile outside the app state.
  - Test from the REPL with synthetic `DragEvent`s sharing one `DataTransfer`, and space the drags out, since a synthetic drag runs start to end in one tick.
  - Where the app has no drag, a handle with pointer events works the same way; `setPointerCapture` throws for a synthetic pointer, so wrap it in a `try`.
- A mock lives in the page you installed it in. With shadow-cljs, every tab is a runtime of its own, and a page reload replaces it with a new one, as the **shadow-cljs** skill says. The mock goes in the tab the human looks at, so evaluate on that tab's runtime, which the **backseat-driver** skill shows how to target. Targeting reaches the runtime asked for from Calva 2.0.608 on. After a reload, the mock is gone with the old page, so install it again in the new runtime. To move between records, switch them in the page rather than navigating: a small dev panel in its own root can fetch the record the way the app gets it, run the app's own load step on it, keep the page's infrastructure keys, and update the URL with `history.replaceState`. The REPL keeps its runtime, and the panel can install the mock again after each load.
- With Replicant, rows that show their position can keep stale numbers after a few reorders. That is a bug in how some Replicant versions update keyed elements that move back to an earlier place: the **replicant** skill, in the replicant plugin, has the bug, the versions it affects, and its workaround.
- `innerText` of a hidden element is empty. A check that reads the DOM uses `textContent`.

## Reference

- [references/render-targets.md](references/render-targets.md): wiring in and separate roots with Replicant (skeletons for both), Reagent and re-frame, other React wrappers, Scittle pages, Joyride, and server-rendered apps.
- [references/packaged-mocks.md](references/packaged-mocks.md): a mock packaged as a page that opens from disk, built with shadow-cljs, with its data cleaned for the recipients and a headless check.

## When this skill falls short

When the work shows that this skill is wrong, or leaves out something it should have said, tell the human what you found. They can open an issue on [awesome-backseat-driver](https://github.com/BetterThanTomorrow/awesome-backseat-driver), where the skill is maintained. The installed skill is a copy that the plugin's next update replaces, so the fix belongs there, not in this file.
