# Dev workspaces for a VS Code extension

When the product is a VS Code extension, the app the workspace runs is the **dev Extension Host**: the Extension Development Host, a second VS Code window, launched from a launch configuration in the product repo, with the extension under development loaded. The **source window** runs the watch tasks and holds Calva's sessions, and the dev Extension Host's extension host connects back to the watch as a shadow-cljs runtime. How to work in that pair of windows is the **repl-driven-extension-dev** skill. This file is about starting and restarting it, and about what a restart reaches.

The dev Extension Host is more than an app. It opens a **test project**, which is a workspace of its own: tasks, Calva sessions, a Joyride activation script, and agents working in its terminals. So the tower comes twice, one inside the other. The source window's operations start and restart the inner window. The inner window starts its own REPLs and reports when they're up.

What follows comes from dev workspaces for ClojureScript extensions that run this way every day, one of them with several watch tasks, a second REPL, a TypeScript build and a `noDebug` launch. Give the dev repo a `dev-environment` skill of its own, in its `.github/skills/`, that tells its agents when to call what, with the project's task labels, builds and launch configuration.

The test project starts itself, with a Joyride namespace and the workspace activation script in its `.joyride/`. Public examples are in [Calva's test data](https://github.com/BetterThanTomorrow/calva/tree/published/test-data/.joyride), [Backseat Driver's example project](https://github.com/BetterThanTomorrow/calva-backseat-driver/tree/master/test-projects/example/.joyride) and [Joyride's example project](https://github.com/BetterThanTomorrow/joyride/tree/master/test-projects/example/.joyride): `src/test_project.cljs` and `scripts/workspace_activate.cljs`.

## Where things live, and what a restart takes

A restart ends one process. What lives in that process goes with it. What lives in another process stays, and so does a child process that the dying one doesn't take down. Before building or calling a restart, know where each thing lives.

| Lives in | Examples | A reload of that window |
|---|---|---|
| VS Code's terminal host | Task processes: the watches, nREPL servers, servers a test project runs as tasks | They keep running, with the same pids and port files |
| The window's extension host | Calva's sessions and its WebSocket server, Joyride's nREPL server, Flares, Joyride atoms, debug session listeners | Gone |
| The window's extension host | An agent running as a VS Code extension, such as Claude Code's extension | The process ends with the window, with its tool calls in progress, which exit with 137, and its background subagents. The conversation resumes from its transcript when someone writes to it |
| A child of the extension host | A jack-in's JVM or Babashka | Outlives it, orphaned, so every reload adds one more. This comes from research into jack-in orphans and wasn't reproduced. A Jack-Out stops the process |
| The window's terminal host | An agent run as a CLI in the integrated terminal | Not observed. Likely survives, as the tasks do |
| The registry and files | The window id in `~/.config/vscode-mcp/registry`, port files | Unchanged. A reload in place keeps the window id. A new window gets a new one |

Two rules follow. A server in a window that reloads often, as the dev Extension Host does after every TypeScript change, runs as a task that Calva connects to rather than as a jack-in, so it survives the reload and leaves no orphan. And anything a restart cuts off has to come back by itself, or someone has to bring it back.

## The source window's library

The namespace `dev-environment`, in the dev repo's `.joyride/src`, has three operations:

| Operation | What it does |
|---|---|
| `start!` | Brings up whatever isn't running: the watch tasks, Calva's connections, the first compiles, and the dev Extension Host with the extension activated. Each step is skipped when it is already so. |
| `restart-watch!` | Disconnects Calva from the watch's nREPL, stops the watch task and waits until its JVM is gone, then does what `start!` does. A dependency or build config change needs it. |
| `restart-dev-extension-host!` | Reloads the dev Extension Host's window and waits until the extension in the new runtime is activated. A change that isn't hot-reloaded needs it, such as TypeScript. |

Each one resolves when the environment is ready, to a map that says what each step found or did, and `:ms`:

```clojure
{:watch-tasks {"App Watch CLJS" :started, "App Watch TS" :was-running},
 :calva :connected, :builds :compiled,
 :dev-extension-host :launched, :runtime-id 5, :ms 20281}
```

- A step's value says whether it found the thing (`:was-running`, `:was-connected`) or did it (`:started`, `:connected`, `:launched`, `:restarted`). An agent reads the map rather than checking each piece again.
- A step that didn't finish in time is `:timed-out`, and the steps that need it are left out of the map.
- An operation that throws reports `{:error message}`. Wrap each operation so that a rejection still reports, since a task's run is never awaited, and a rejection there is lost.
- An atom `!reports` keeps each operation's last map by name, and each map is printed. An agent reads it after the human ran the task.
- A connection the rest doesn't need, such as a docs server's REPL, comes last, so the dev Extension Host doesn't wait for it.
- A task the label doesn't find, because a branch of the product repo renamed it, is `:not-found` in the map. `executeTask` of nil throws.

The map ends at the dev Extension Host's extension. The test project's sessions come back on their own a few seconds later, and their readiness is the test project's to report (Crossing into the dev Extension Host).

The agent calls the operations through `joyride_evaluate_code` with `awaitResult: true`. The human runs them with three tasks, and **Start dev environment** is the default build task. The product repo's own default build task then needs `isDefault` off, since two defaults make cmd+shift+b show a picker.

```json
{"id": "devEnvironmentStart", "type": "command", "command": "joyride.runCode",
 "args": "(require '[dev-environment] :reload) ((resolve 'dev-environment/start!)) \"ok\""}
```

`require` finds the namespace when the dev repo is the workspace's first folder, since Joyride's classpath is the first folder's `.joyride/src`. When the product repo comes first, load the file by its path from there: `(joyride/load-file "../app-dev/.joyride/src/dev_environment.cljs")`.

Nothing starts the source window's dev environment when the window opens. The human often has many projects open, and starts one with the task when they want it. The dev Extension Host's test project is different: its window is opened as part of the dev environment starting, so it starts its REPLs when it opens.

## Readiness, step by step

Each step waits for a signal the next step needs. Files with modification times carry most of them, compared with each other so that a file from an earlier run doesn't count.

| Step | Ready when |
|---|---|
| A watch task | Its server answers, by its port file and an open port. `vscode/tasks.taskExecutions` is the second check: right after a window reload it doesn't yet list tasks that are still running, and after `terminate` it still lists a task that is ending. Find a task by its label and its folder, `(.. task -scope -name)`. |
| The watch's nREPL | The port file was written at or after the task started, and its port takes a connection. |
| Calva connected | Calva's `listSessions` has the session key. Run `calva.connect` with the connect sequence without awaiting it, since its promise can resolve before the sessions are up. Then poll the sessions. |
| shadow-cljs builds | `.shadow-cljs/server.token`, which shadow-cljs writes when its server starts in the watch's JVM, is newer than the port file, and each build's output is newer than the token. |
| TypeScript | `tsconfig.tsbuildinfo` is not older than the newest `.ts` source. See below. |
| The dev Extension Host | An extension host runtime that connected after the launch has the extension activated. See below. |
| The test project | Its own report, read in its window (Crossing into the dev Extension Host). |

### TypeScript with `incremental`

tsc with `"incremental": true` compares contents and keeps a hash of each source in its build info. A watch that starts with nothing to compile leaves the build info and every output alone. So "compiled since the watch started" never comes true, and a wait for it blocks until it times out. Compare the build info with the newest source instead.

That check can stay false as well. A git checkout or a `stash pop` touches sources that tsc already compiled, and tsc leaves the build info alone. Give the wait a short budget, report `:unconfirmed` when it runs out, and let the dev Extension Host launch anyway. Wait for TypeScript only when this run started its watch. A watch that was already running keeps up, and a check against it adds a wait that rarely helps.

### Activation

The extension host target is one runtime of the extension's shadow-cljs build. It isn't always the only one. A unit test watcher that loads the build's output connects a runtime too, with no `vscode` in it. Calva's `listSessionsAndRuntimes` lists the build's runtimes, each with its `sinceInst`. Check each runtime that connected after the launch, and take the one where the extension is activated.

Evaluate the check from the `clj` session with shadow-cljs's `cljs-eval` and the runtime's id. Through Calva's `evaluate` with a `targetRuntimeId`, the evaluation can land in the session's pinned runtime instead:

```clojure
(= ["true"] (:results (shadow.cljs.devtools.api/cljs-eval
                       :app-lib
                       "(some-> @app.util/vscode (.. -extensions (getExtension \"publisher.app\") -isActive))"
                       {:runtime-id 5})))
```

`isActive` is true when `activate` has finished. A value the extension stores early in `activate`, such as the `vscode` module or its context, comes before that. From inside the dev Extension Host, `(.-extensionPath (vscode/extensions.getExtension "publisher.app"))` says whether the extension there is the repo's or an installed one.

## The dev Extension Host's debug session

The dev Extension Host is a debug session of the launch configuration. `vscode.debug` lists no sessions, so the library keeps its own: listeners on `onDidStartDebugSession` and `onDidTerminateDebugSession`, in a `defonce` so a reload of the namespace keeps them. Use the launch configuration the human uses. VS Code keeps it in the workspace's `state.vscdb`, under `debug.selectedconfigname`.

- **Launch** with `vscode.debug.startDebugging` and the product folder.
- **Restart in place** with `workbench.action.debug.restart` and the session's id. The window reloads, which takes a few seconds.
- **A debugged launch** keeps the session through a restart. The root session's terminate event fires, but the session lives on as the parent of a child session, so the library finds it through a running child's `parentSession`.
- **A `noDebug` launch** loses the session on a restart. The terminate event fires, the active debug session becomes nil, and the reloaded window runs on without a session. No API reaches it as a debug session after that. A launch of the same configuration reuses that window, so a restart with no session is a launch, and there is still one window. Whether the dev Extension Host runs is a question for its runtime, not for the session. When a check skips the runtime because there is no session, every `start!` reloads a healthy host.
- **Stopping and launching at once** reloads the closing window, which comes up without an extension host. Wait until the session has ended, then give the window a few seconds to close.
- **A new watch** has a new shadow-cljs server, and a dev Extension Host from before doesn't reconnect to it. Restart the host after the watch has started. A host with a session and a watch that was already running gets a grace period of some seconds to reconnect.
- **After a TypeScript change**, the dev Extension Host loads what is in `out/` when it restarts. Restart once tsc has compiled the change.

## Restarts in the source window

- **The watch.** Disconnect Calva from that connection by its `clientKey`, which Calva's `listSessions` gives for each session, since `calva.disconnect` without a target opens a quick pick. Terminate the task's execution. Then wait until the task is gone, its JVM has exited, and its port is closed. A server exits some seconds after its task is terminated, so the port is the signal that counts. shadow-cljs writes the JVM's pid to `.shadow-cljs/server.pid` when its server starts, and when the pid file is newer than the port file it belongs to this JVM. Send it a SIGTERM when it still runs after 20 seconds.
- **Another watch task.** Terminate its execution, wait until it is gone from `taskExecutions` and its port, if it has one, is closed. Then call `start!`. A `start!` right away can find the task still running and leave it.
- **A reload of the source window** keeps the background tasks running. Calva's connections are gone, and so is Joyride's state, such as `!reports` and the debug session listeners. The dev Extension Host window stays up, and its runtime stays connected to the watch. A `start!` some seconds later reconnects Calva and finds the rest running, in about a second. A `start!` right after the reload would find the task list still empty, so the check for a running watch asks its port first.

## Without a library

A workspace without a dev-environment library restarts through the editor's own means, from Joyride: the project's watch task, Calva's commands and the debug launch, never a second copy of a process started in the agent's own terminal. Give each command its target, so that nothing opens a quick pick, and wait for each step to finish before the next. The steps above hold the same way: disconnect Calva by the `clientKey` from Calva's `listSessions`, end the watch and wait until its port is closed, start it, and then restart the dev Extension Host, in place or once the old window has closed. The **joyride** skill's `references/vscode.md` and `references/calva.md`, which come with Joyride, have the task and Calva parts.

## When a restart doesn't bring it back

When the extension host target doesn't come back after a restart, with the library or without it, try once more. When the second try doesn't bring it back either, read what the call returned and the watch's output, and tell the human what you found in a line or two.

## Crossing into the dev Extension Host

A restart of the dev Extension Host, and a watch restart, which restarts it too, reach into a workspace where other people and agents work. The library can't see them, so the agent that calls it looks first.

**Before a restart.** Find out who works in the dev Extension Host. A restart kills an agent's work in progress there, a test protocol running in its window, and a debugger paused at a breakpoint. Look in these places:

- The harness's list of sessions. Agent sessions running in the dev Extension Host, in an extension or in a terminal, are named after the test project's folder and have it as their working folder.
- The REPL output log, through `clojure_repl_output_log`: evaluations from the last few minutes by a `who` other than yours. `ui` is the human evaluating from the editor. Backseat Driver's evaluation results also name the other evaluators since your last call.
- Joyride, in the source window: `vscode/debug.activeStackItem` is set while a debugger is paused, and `vscode/tasks.taskExecutions` and `vscode/window.terminals` show the tasks and terminals that run, such as a test run.

When someone is using it, tell the agent or ask the human, and restart when they are done or agree. When nobody is, restart, and say in the chat what you restarted and what came back.

**An agent inside the dev Extension Host never restarts it.** It runs in the window it would reload, and its own call dies with exit 137 before it can see the result. It asks the source window's agent, by a message between sessions, and says what change needs the restart.

**After a restart.** The test project's activation script brings its sessions back by itself, a few seconds after the extension is activated. The source window's map can't know when that is done. Read the test project's own report in its window before calling it ready: its Joyride atom, such as `@test-project/!reports`, through `bb mcp` with the window's id, or its sessions through Backseat Driver. A test project's start reads each of its servers by port file and open port before it trusts the task list, since the list is empty early after the reload.

**The test project's servers.** Its REPL servers run as tasks, so they survive the reload, and the start only connects Calva to them again. Two traps to know about:

- Closing a Flare leaves Calva's WebSocket server listening for the page to come back. `calva.disconnect` with `{wsServerPort <port>}` ends it.
- Joyride's `startNReplServer` rejects when a server runs, and `stopNReplServer` rejects when none does. Calva's source shows a jack-in into Joyride logging that rejection without going on, so it would hang (read in the code, not watched). A start that finds Joyride's nREPL running connects through its `.joyride/.nrepl-port` instead, and that is seen to work.

## Trying it

Try each operation from each state it can meet, and count the dev Extension Host windows after each run. The window registry lists them: `bb list --all` in `~/.config/vscode-mcp/registry`.

1. From cold. To get there, close the dev Extension Host's window from its own runtime with `workbench.action.closeWindow`, run `calva.disconnect` with `{disconnectAll: true}`, terminate every task execution, and wait until the port files are gone.
2. From each partial state: no host, a host without a session, the watch stopped, one other watch task stopped.
3. With everything running. That should take well under a second and change nothing.
4. After the human reloads the source window and runs the task. Then from an operation run right after a reload, while the task list is still empty.
5. Each restart, then `start!` again, then the test project's report in the dev Extension Host.
6. The failure paths, as probes: a label that isn't found, a REPL task that ends before its port, an operation that throws.

Before each run that restarts the dev Extension Host, check for agents working there. A first `start!` that stalls points at a readiness check whose signal never comes. Read what each step's signal is right now, the files' times, the sessions and the runtimes, before changing the code.
