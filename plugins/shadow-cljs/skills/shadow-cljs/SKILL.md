---
name: shadow-cljs
description: "Working with a shadow-cljs build through its watch: reading the build's completion line after an edit, keeping the build at zero warnings, compiling through the watch instead of next to it, and the build's REPL runtimes, with an agent's own page, page reloads and the cljs.user trap. Use when: editing ClojureScript in a shadow-cljs project, checking whether a change compiled, fixing build warnings, compiling or building while a watch runs, restarting a shadow-cljs watch, choosing or opening a browser runtime for the REPL, a page reload broke the REPL, the REPL evaluates in the wrong tab, evaluating in cljs.user, or working with shadow-cljs.edn."
---

# shadow-cljs

In a shadow-cljs project, the watch is the build. It compiles each save, holds the build's REPL, and hot-reloads the runtimes that run the build: the browser tabs and Node processes that load its output. This skill is about working with the build through its watch.

It stands on the **clojure** skill, in the clojure plugin, for REPL-first work in any dialect, and on the **backseat-driver** skill, which comes with Backseat Driver, for the sessions, builds and runtimes its tools list, and for evaluating on a given runtime.

## Read the completion line after every edit

After each edit to a file the build compiles, read the watch's output before the next change. It is the ground truth for whether the change compiled. For each build it compiles, the watch prints:

```
[:app] Compiling ...
[:app] Build completed. (181 files, 180 compiled, 0 warnings, 3.74s)
```

When the build fails, `[:app] Build failure:` and the error take the place of the completion line. Each warning in the project's code follows the completion line as a block numbered `WARNING #1`, `WARNING #2` and so on, with the file, line and column, and the message.

The watch prints where it was started. When the editor's REPL connection started the builds, as Calva does when it connects to shadow-cljs and starts the builds chosen for it, the lines come to the REPL's output. With Backseat Driver, `clojure_repl_output_log` has them, as `otherOutput` entries:

```
query:  [:find ?l ?text
         :in $ ?since
         :where [?e :output/category "otherOutput"]
                [?e :output/line ?l]
                [(> ?l ?since)]
                [?e :output/text ?text]
                [(re-pattern "Build completed|Build failure|The build failed") ?re]
                [(re-find ?re ?text)]]
inputs: [<the last line you have read>]
```

A watch started in a terminal, such as `npx shadow-cljs watch app`, prints in that terminal. When you can't read it, compile through the watch from the REPL (below), and the evaluation's output has the completion line.

## Zero warnings

Keep the build at 0 warnings. A warning points at a real problem, such as a wrong arity, an undeclared var or a type the compiler couldn't infer. Fix it before the next change, since warnings pile up and hide the new one.

The count includes warnings in the libraries the build uses, which the project can't fix where they are. On a recompile, they are listed briefly under `Warnings in Library Code:`. Tell the human about them, so that a new warning in the project's own code still stands out.

## Compile through the watch

While the watch runs, read its output and run the project's tests, rather than starting a compile of your own. A compile or release of the same build next to the watch, such as `npx shadow-cljs compile app` or the project's compile script in a terminal, is a second build that writes to the output folder the watch writes to, and the watch doesn't know about it. Run one only when the human asks for it.

To compile now, ask the watch:

```clojure
(shadow.cljs.devtools.api/watch-compile! :app)
```

Evaluate it in the `clj` session of the JVM that runs shadow-cljs. With Calva, that is the `clj` session on the same connection as the build's `cljs` session, with the same `clientKey` in `clojure_list_sessions`. It compiles the build in the watch, prints the completion line, and returns `:ok`, `:error`, or `:watch-not-running`. `(shadow.cljs.devtools.api/active-builds)` returns the builds the watch runs, such as `#{:app :test}`, and in that JVM, `(shadow.cljs.devtools.api/compile :app)` hands the compile to the watch when the build runs there.

Restarting the watch is a different thing. The one build stops and starts again, and no second build runs next to it. When the project has its own way to restart its watch, such as the task that runs it, use that. From the REPL, in the same `clj` session:

```clojure
(shadow.cljs.devtools.api/stop-worker :app)
(shadow.cljs.devtools.api/watch :app)
```

After a restart, reload the pages and restart the processes that run the build, so every runtime runs what the new watch built. The human reloads their own tabs. A runtime whose JS came from a shadow-cljs process that has since restarted doesn't connect again, and says `Stale Output! Your loaded JS was not produced by the running shadow-cljs instance. Is the watch for this build running?`

## The build's runtimes

Every browser tab and every Node process that loads the build's output is a runtime of its own, with an id of its own. A build that two Node processes run lists two runtimes. A page reload, or a restart of the process, replaces the runtime with a new one, with a new id, and what the REPL defined in the old one is gone. After a reload, list the runtimes again before you target one. Listing runtimes, evaluating on one with `targetRuntimeId`, and why a var defined on one runtime is `nil` on another are in the **backseat-driver** skill.

### The first runtime keeps the REPL

The build's REPL evaluates in the first runtime that connected, until that runtime disconnects or another one is chosen. Then the runtime that has been connected the longest takes it. A runtime that connects later doesn't. So:

- When you need a runtime for the build, open a page of your own, such as a headless browser on the app's URL, and leave the human's tabs alone. Target your page by its runtime id. Something in its URL, such as `?agent=<who>`, tells it apart from the human's tabs, as the backseat-driver skill says.
- While your page runs, a reload of the human's tab makes your page the oldest runtime, and the human's evaluations land in it. End your page when you're done with it.
- With `:repl {:runtime-select :latest}` in `shadow-cljs.edn`, the newest runtime takes the REPL instead, and your page takes it from the human's tab as it connects.

## Evaluate in a namespace of your own

Every `require` evaluated in `cljs.user` makes `cljs.user` depend on that namespace in the build. When the project has its own `cljs/user.cljs`, a save of such a namespace can drop `cljs.user`'s output, and the next page reload can't start the REPL.

So evaluate in a namespace of your own. Start with an `ns` form, such as `(ns agent.scratch (:require [my-app.core :as core]))`, and make the evaluations after it in that namespace.

When it has happened, restart the build's watch, as above, and reload the pages after it.

## When this skill is wrong

When this skill was wrong, or missed something you needed, tell the human, who can open an issue on [awesome-backseat-driver](https://github.com/BetterThanTomorrow/awesome-backseat-driver/issues).
