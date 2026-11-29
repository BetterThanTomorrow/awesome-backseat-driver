# Packaged mocks: a page that opens from disk

A packaged mock lets people who can't run the app try an idea themselves: users, customers or partners. Each mock becomes a folder, and a zip of it, that opens in a browser straight from disk with no server. Every control works except the ones that would reach a server.

Develop the mock live first, as SKILL.md describes. Package it once the human has looked at it in the app, and package again after every change. The skeletons here are for a ClojureScript app built with shadow-cljs. The principles carry over to other stacks.

## What a folder holds

- An `index.html` shaped like the page the app's server renders, or like the page an E2E harness serves from fixtures, when the project has one. It links the app's CSS and the compiled `main.js`, then inlines the data the app normally gets from the server, and calls the app's entry point. Its last call is the mock's exported start function.
- The CSS, the images the page asks for, and `js/main.js`, copied in.
- The page's language, when the app takes its locale from the page (for example from `<html lang>`), set to what the recipients read.

Put the folders and zips in a git-ignored build directory, such as `target/`.

## The build

Make a release build in the running shadow-cljs JVM. Pass the build config as data to `shadow.cljs.devtools.api/release*`, with a build id and an output directory of its own. That needs no entry in `shadow-cljs.edn` and leaves the watch builds alone, since it writes nowhere the watch writes:

```clojure
(shadow/release* {:build-id :my-mocks
                  :target :browser
                  :output-dir "target/my-mocks/.build/js"
                  :asset-path "js"
                  :compiler-options {:optimizations :simple}
                  :modules {:main {:entries '[my.app.entrypoint my.app.mock-page]}}}
                 {})
```

The **shadow-cljs** skill, in the shadow-cljs plugin, says why a compile or release of one of the watch's own builds goes through the watch instead.

Use `:optimizations :simple`. With `:advanced`, the compiler may inline or rename the functions the mock redefines, and the redefinition would not take effect. Build once per packaging run and copy `main.js` into every folder.

## The page namespace

A small namespace has an `^:export start` that the page calls once the app has drawn. It fixes what only a page opened from disk needs, and then calls the mock's `install!`:

- **Absolute paths.** An image or link the app asks for by absolute path (`/assets/...`) doesn't exist on disk. Redefine the view that draws it to use a path relative to the folder, with the same `set!` and marker pattern as the mock.
- **Server calls.** Saving and other writes go to a server that isn't there. A browser refuses a fetch to a `file://` address, and a button can be left spinning. The mock replaces those actions with a toast that says it is a mock. Put that in the mock itself, not the page, when the mock also changes app state live.
- **Icon fonts.** An icon kit loaded by script from a CDN can work on a page opened from disk, as long as there is an internet connection. Check it before you bundle anything.

## The data in the folder

Take the data the way the app's server or the E2E fixtures produce it, and clean it with a pure function in a `.cljc` namespace, so that the packaging and the live mock share it. A zip carries all the data, not only what is on screen. So the cleanup removes everything the recipients may not see, and the packaging checks that before it writes the folder and throws when the check fails. Choose data that shows the idea without distracting warnings. Remove a distraction at its root, in the data, rather than hiding it in the view.

## The headless check

A Node script with Playwright opens every folder's `index.html` as a `file://` URL in headless Chromium, never headed. For each folder it reports page errors, failed requests, the mock's `data-mock-*` markers on screen, whether images loaded, and whether a save shows the toast without a write request. It saves screenshots. Add checks particular to the mock, such as opening a modal or comparing what two views show for the same item. A full-page screenshot captures no more than the viewport when the app scrolls inside its own panes, so scroll to what matters first.
