# Patterns, layer by layer

Working code for each layer of a dev workspace, taken from a workspace used every day and with its names made generic. `app` is the product repo's workspace folder, `app-dev` the dev repo's, and `app-clj` and `app-cljs` the main checkout's REPL sessions. The traps found so far close the file.

Worktree code is in the **bbg** skill's `references/worktrees-vscode-part.md`, in the babashka plugin: tasks made per instance with `shell-task`, `run-to-end+`, `wait-for+`, `port-listening?+`, the pickers, the agent API with its status atom, and connecting Calva under a worktree's name. The code here uses those helpers by name. It writes the worktree commands as `bb worktree`, `bb lock` and `bb claim`, as a project with the library as a git dep runs them. A project that reaches them through a bbg writes `bbg` instead.

## 1. Backing services

### One file names the machine in use

When the services can run on more than one machine, such as two VMs where one can be provisioned while the other is used, a file in the dev repo says which one the tunnel goes to. A task writes it from a picker, and every later step reads it.

```json
{"id": "machine", "type": "pickString", "description": "Machine", "options": ["machine1", "machine2"]}

{"label": "select machine", "type": "shell",
 "command": "printf '%s\\n' \"${input:machine}\" > .machine",
 "options": {"cwd": "${workspaceFolder:app-dev}"},
 "presentation": {"reveal": "silent", "close": true, "panel": "shared", "showReuseMessage": false},
 "problemMatcher": []}

{"label": "tunnel", "type": "shell",
 "command": "./bin/tunnel.sh \"$(cat .machine)\"",
 "options": {"cwd": "${workspaceFolder:app-dev}"},
 "isBackground": true, "...": "a readiness matcher, as in section 3"}
```

Tasks that work on a machine other than the one in use, such as provisioning, take the machine from the picker directly and leave the file alone, so a running workspace stays up while the other machine is provisioned.

### Wait at the level the start needs

A bb task waits for each service in the order the system's start uses them, and at the level the start uses them: first the TCP port, then a request a client makes, such as a query against each database the start reads. When the services need preparing, such as building indexes after a restore, the prepare step writes a small EDN file of how it went, and the wait prints it, so the human sees why the start may be slow.

```clojure
wait-for-services
{:doc "Wait until the backing services answer what the system's start asks of them. Usage: bb wait-for-services [--timeout 900]"
 :task (services/wait! (cli/parse-opts *command-line-args* {:spec services/cli-spec}))}
```

Leftover background work on a service, such as replication that is still running, doesn't fail the wait when the system can start next to it. Let the start code retry instead (section 5).

## 2. Shell

### Thin tasks over tested scripts

```clojure
{:paths ["scripts"]
 :deps {org.babashka/cli {:mvn/version "0.2.23"}}
 :tasks
 {:requires ([babashka.cli :as cli] [services])

  wait-for-services
  {:doc "..."
   :task (services/wait! (cli/parse-opts *command-line-args* {:spec services/cli-spec}))}

  test:services
  {:doc "Run the services script tests"
   :task (do (require 'services-test)
             (let [{:keys [fail error]} (clojure.test/run-tests 'services-test)]
               (when (pos? (+ fail error))
                 (throw (ex-info "tests failed" {:babashka/exit 1})))))}}}
```

The `:doc` says what the task does and how to call it, since agents read `bb tasks` to find their way.

### A shared command wrapped in the lock, headless

```clojure
e2e
{:doc "Run the E2E suite, headless, for the main checkout or the worktree <name>, one run at a time across checkouts. Usage: bb e2e [<name>] [-- <args>]"
 :task (let [[worktree & more :as args] *command-line-args*
             named? (and worktree (not (str/starts-with? worktree "-")))]
         (-> (p/shell {:continue true
                       :extra-env {"JAVA_TOOL_OPTIONS" "-Djava.awt.headless=true"}
                       :cmd (concat ["bb" "lock" "e2e"]
                                    (when named? ["--worktree" worktree])
                                    ["--" "bb" "test:e2e"]
                                    (if named? more args))})
             :exit
             System/exit))}
```

`shell` takes the command vector through `:cmd`. With `:continue true`, a command that fails doesn't throw: `shell` returns the process, its `:exit` holds the exit code, and the task exits with it. The lock is held by the `lock` process. Run the task in the background from an agent, since a foreground command that times out ends the wrapper and frees the lock while the suite may still hold its port.

### An agent's own browser runtime

A shadow-cljs build's REPL needs a page that runs the build, and an agent leaves the human's tabs alone. Why, and what an agent's page does to the human's evaluations, is in the **shadow-cljs** skill, in the shadow-cljs plugin, under "The first runtime keeps the REPL". A bb task opens the page: `bb agent-page <who> [<worktree>]`. The task asks `bb worktree port` for the app's port, adds `agent=<who>` to the URL so the runtime can be told apart, and replaces itself with a Node script that runs Playwright's headless Chromium and keeps the page open until the process is ended. The script reloads the page until the console says `shadow-cljs: ... ready`, since the first build may still be compiling when the page first loads, and closes the browser on SIGTERM, SIGINT and SIGHUP, so an agent ends its page by ending the process.

## 3. Tasks

### A background process with a readiness signal

```json
{"label": "app repl", "type": "shell",
 "command": "clojure -M:dev:test:app-dev -m nrepl.cmdline --middleware \"[cider.nrepl/cider-middleware]\"",
 "options": {"cwd": "${workspaceFolder:app}",
             "env": {"JAVA_OPTS": "-Djava.awt.headless=true"}},
 "isBackground": true,
 "presentation": {"reveal": "always", "panel": "dedicated", "group": "app", "close": true},
 "problemMatcher": {"owner": "app-repl",
                    "pattern": {"regexp": "^(~never~)(.*)$", "file": 1, "message": 2},
                    "background": {"activeOnStart": true,
                                   "beginsPattern": ".",
                                   "endsPattern": "nREPL server started"}}}
```

A background matcher needs a `pattern`, and `^(~never~)(.*)$` matches no line, so the task reports no problems. The `endsPattern` is the line that says the process is ready, and a task that `dependsOn` this one starts when that line shows. A watcher with no ready line uses `"endsPattern": "."`. Tasks that belong together share a `presentation.group`, so their terminals open side by side.

### Chains

```json
{"label": "services: start", "dependsOn": ["select machine", "services: launch"], "dependsOrder": "sequence",
 "group": {"kind": "build", "isDefault": true}, "problemMatcher": []}
{"label": "services: launch", "dependsOn": ["machine: run", "engines"], "dependsOrder": "parallel", "problemMatcher": []}
{"label": "engines", "dependsOn": ["wait for services", "engines: launch"], "dependsOrder": "sequence", "problemMatcher": []}
{"label": "engines: launch", "dependsOn": ["app: connect", "test watcher"], "dependsOrder": "parallel", "problemMatcher": []}
{"label": "wait for services", "dependsOn": ["tunnel"], "dependsOrder": "sequence", "type": "shell", "command": "bb wait-for-services", "...": "..."}
{"label": "tunnel", "dependsOn": ["wait for ssh"], "dependsOrder": "sequence", "...": "a background task, ready on the remote's login banner"}
```

A process that never ends and has no ready line, such as the VM's own run, goes in parallel with the chain that waits for it to answer, here through `wait for ssh`. Each wait in the chain is a bb task that ends when its thing answers. `group` with `isDefault` puts the entry points at the top of the build task list. Steps a human never runs alone keep the `area: action` form with a second word, like `engines: launch`, so the list reads as a tree.

### A task that runs Joyride

```json
{"id": "swapMachine", "type": "command", "command": "joyride.runCode",
 "args": "(require '[machine-swap] :reload) (machine-swap/swap-machine!) \"ok\""}

{"label": "services: swap machine", "type": "shell", "command": "echo ${input:swapMachine}",
 "problemMatcher": [],
 "presentation": {"reveal": "silent", "close": true, "panel": "shared", "showReuseMessage": false}}
```

`:reload` makes an edit to the namespace count at the next run, without reloading the window. The trailing `"ok"` gives the input a string to echo.

### Stopping, top down

Stopping ends the task executions by label and disposes their terminals. An SSH session that holds a tunnel gets an end-of-transmission first, so the remote side closes the session rather than leaving it to time out.

```clojure
(defn- task-terminal? [label terminal]
  (let [n (some-> terminal .-creationOptions .-name)]
    (and n (or (= n label) (.startsWith n (str label " ("))))))

(defn end-tunnel! []
  (doseq [t (.-terminals vscode/window)]
    (when (task-terminal? "tunnel" t)
      (.sendText t "\u0004" false)
      (.dispose t)))
  (terminate-tasks! ["tunnel"]))
```

VS Code can add a suffix in parentheses to a task's terminal name, which is why the match also takes `label (`. The stop task's chain ends with a step that disposes terminals left behind, so the next start finds none.

### Restarting a configured task

```clojure
(defn- running? [label]
  (some #(= label (some-> % .-task .-name)) (.-taskExecutions vscode/tasks)))

(defn ^:async restart-task! [label]
  (let [_ (doseq [ex (.-taskExecutions vscode/tasks)]
            (when (= label (some-> ex .-task .-name))
              (.terminate ex)))
        _ (await (wait-for+ #(not (running? label)) 20000))
        task (some #(when (= label (.-name %)) %)
                   (await (vscode/tasks.fetchTasks)))]
    (if task
      (await (vscode/tasks.executeTask task))
      (throw (js/Error. (str "Task not found: " label))))))
```

`terminate` returns before the process has ended, and the execution stays in `taskExecutions` until VS Code reports the end. Wait until it is gone, since `executeTask` of a task that still runs does nothing. A process that holds a port is also waited for with `wait-for+` and `port-listening?+`, until the port is free.

### Running a configured chain and waiting for its end

`executeTask` resolves when the process starts. To wait until a configured task has run, with the tasks it depends on, listen for the end of its process, and reject when one of its dependencies fails, since VS Code then never runs it:

```clojure
(defn run-with-dependencies+ [label dependency-labels timeout-ms]
  (.then (configured-task+ label)        ; the task from vscode/tasks.fetchTasks, or an error naming the label
         (fn [task]
           (js/Promise.
            (fn [resolve reject]
              (let [!sub (atom nil)
                    !timer (atom nil)
                    done! (fn [settle value]
                            (some-> @!sub .dispose)
                            (js/clearTimeout @!timer)
                            (settle value))]
                (reset! !sub (vscode/tasks.onDidEndTaskProcess
                              (fn [e]
                                (let [ended (.. e -execution -task -name)
                                      exit-code (.-exitCode e)]
                                  (cond
                                    (= label ended) (done! resolve exit-code)
                                    (and (some #{ended} dependency-labels) (not= 0 exit-code))
                                    (done! reject (js/Error. (str "The task \"" ended "\" failed. Its terminal says why."))))))))
                (reset! !timer (js/setTimeout #(done! reject (js/Error. (str "Gave up waiting for \"" label "\"."))) timeout-ms))
                (-> (vscode/tasks.executeTask task)
                    (.catch #(done! reject %)))))))))
```

This lets Joyride reuse a chain from `tasks.json`, such as opening the tunnel and waiting for the services, instead of keeping a second copy of it.

## 4. The VS Code part

### Evaluating in Calva's sessions

Calva's API evaluates in any connected session by its key. That is how one operation reaches every running system, in the main checkout and in each worktree.

```clojure
(defn calva-repl []
  (some-> (vscode/extensions.getExtension "betterthantomorrow.calva") .-exports .-v1 .-repl))

(defn evaluate+ [session-key code]
  (-> (.evaluateCode (calva-repl) session-key code "user")
      (.then (fn [r]
               (if (.-error r)
                 (throw (js/Error. (str session-key ": " (or (.-errorOutput r) (.-error r)))))
                 (.-result r))))))

(defn ^:async system-sessions
  "The keys of the clj sessions where a system runs."
  []
  (let [session-keys (->> (.listSessions (calva-repl))
                          (filter #(= "clj" (.-replType %)))
                          (map #(.-replSessionKey %)))
        running (await (js/Promise.all
                        (clj->js (map (fn [k]
                                        (-> (evaluate+ k "(some? (some-> (find-ns 'integrant.repl.state) (ns-resolve 'system) deref))")
                                            (.then #(when (= "true" %) k))
                                            (.catch (constantly nil))))
                                      session-keys))))]
    (vec (remove nil? running))))

(defn one-at-a-time+ [f+ xs]
  (reduce (fn [p x] (.then p (fn [_] (f+ x)))) (js/Promise.resolve nil) xs))
```

The result comes back printed, as a string. Halting and starting go one session at a time, since the systems share the services and start faster without competing.

### An operation under running upper layers

Moving the services to another machine, from a Joyride namespace:

1. Ask the human to confirm in a modal warning, naming the sessions whose systems will halt.
2. Boot the other machine as a task next to the running one, and wait until it answers.
3. Find the sessions where a system runs, keep them in an atom, and halt each.
4. End the tunnel, and wait until its local port is free.
5. Write the machine file, then run the configured chain that opens the tunnel and waits for the services, with `run-with-dependencies+`.
6. Start the systems again, one at a time, collecting the sessions where it failed.
7. Stop the old machine when every system started, and keep it running when one didn't.

Each step reports to a progress notification. The atom of halted sessions is there so a stop halfway can be finished from the REPL. The final message names the sessions that didn't start, and tells the human to reload the app's tabs, since they hold data from the old machine.

### Custom REPL commands for the human

A form the human runs by hand in a given session, such as restarting a build's watch, is a custom REPL command in the workspace settings, bound to the session by name:

```json
{"name": "Restart the app watch (stale cljs REPL), then reload the page",
 "key": "w", "repl": "app-clj", "ns": "user",
 "snippet": "[(shadow.cljs.devtools.api/stop-worker :app) (shadow.cljs.devtools.api/watch :app)]"}
```

An agent evaluates the same form in the same session, and the contract says when.

## 5. The REPL

### Start code from the dev repo, loaded on connect

```json
{"name": "app-start",
 "projectRootPath": ["..", "app"],
 "projectType": "deps.edn",
 "cljsType": "shadow-cljs",
 "menuSelections": {"cljAliases": ["dev", "test", "app-dev"],
                    "cljsLaunchBuilds": ["app"], "cljsDefaultBuild": "app"},
 "afterPrimaryReplConnectedCode": ["(load-file \"../app-dev/dev/app_start.clj\")",
                                   "(dev.app-start/start!)",
                                   "(require 'user)"],
 "replSessionNames": {"primary": "app-clj", "secondary": "app-cljs"}}
```

`projectRootPath` is relative to the first workspace folder, the dev repo. The start file is loaded by path, so it needs nothing on the product's classpath to be found.

### The dev repo's `dev/` on the product's classpath

Dev-only code the product's REPL requires, such as a dev login route or UI mocks, lives in the dev repo's `dev/` folder, which has its own `deps.edn`. A user-level alias in `~/.clojure/deps.edn` puts it on the classpath, and the REPL task and the connect sequence name the alias:

```clojure
{:aliases {:app-dev {:extra-deps {app/dev-tools {:local/root "/absolute/path/to/app-dev/dev"}}}}}
```

The product's `deps.edn` stays as the team has it. The dev repo's README tells a fresh machine to add the alias.

### A start that halts first, takes overrides, and retries what passes

```clojure
(defn start!
  ([] (start! {}))
  ([overrides]
   (when state/system
     (irepl/halt))
   (let [config (app-config overrides)]          ; the product's config, merged with dev-only keys and `overrides`
     (irepl/set-prep! #(ig/prep config)))
   (go!)                                          ; integrant.repl/go, retried on the failures below
   :started))
```

- **Overrides** are a map, or a function of the loaded config that returns one, merged into the config per top-level key. A worktree's system starts with overrides that give it its own port and turn off what one system may run against the shared services: scheduled jobs, migrations, index or view writes, subscriptions, and client ids that must be unique.
- **Dev-only parts** of the system, such as a login route that answers requests from this machine only, join through the config the start code builds, not through the product's code.
- **Retries** cover failures that pass by themselves, such as a database that drops connections while it replicates, or a broker that answers some time after its tunnel opens. The retry halts what started, waits, and tries again within a time budget, and prints each retry so the human sees why the start takes long. Any other failure is thrown at once.
- **Client libraries that cache connections** for the life of the JVM, such as a database peer, get their resources shut down before a retry and before the services move, or the next connect reuses the dead connection.

## Traps

Each of these has cost time before.

### Tasks

- `executeTask` of a background task resolves when the process starts, not when its matcher sees the ready line.
- `executeTask` of a task that runs does nothing. A restart ends it, waits, and starts it.
- A window reload leaves background tasks running, with their pids and port files. A task that depends on one then waits for a ready line that won't come again. Call what the dependent task would have run instead. The **joyride** skill's `references/vscode.md`, which comes with Joyride, has the details, and the trap of starting a compound task that only depends on the connect task.
- Right after a reload, `taskExecutions` doesn't yet list the tasks that kept running. A start that trusts it starts them again, and VS Code asks the human which instance to terminate. Ask the process first, by its port file and an open port.
- After `terminate`, the task stays in `taskExecutions` until VS Code reports its end, and its server exits some seconds later. Wait for the port to close.
- `.vscode/tasks.json` in a folder that had no `.vscode` when the window opened isn't read until the window reloads. `fetchTasks` doesn't list its tasks.
- `fetchTasks` gives no task for a label a branch has renamed, and `executeTask` of nil throws. Report the label as not found.
- Tasks made from the API can't define a problem matcher. Neither Joyride nor an agent can read a task's terminal output, from any kind of task. Readiness comes from outside, through ports, files and queries, and results come through exit codes, files or the REPL.
- A one-shot command that fills in for a watcher an agent can't read runs the same full suite the watcher runs, not a subset.

### Joyride

- Joyride runs SCI, so its async functions follow SCI's rules, which the **clojure** skill, in the clojure plugin, has in `references/runtime-patterns.md`: an `^:async` function waits only for the `await`s in its last body form, so a body of several forms goes in a `do`, and an anonymous async function is written `(^:async fn [] …)`. A sequence of steps reads well as `let` bindings, with `_ (await …)` for a step without a value.
- `showInformationMessage` and its siblings return a promise that resolves when the human closes the message. Awaiting one inside the steps keeps the operation from finishing until someone clicks. Show messages from a `.then` outside the awaited steps.
- With Joyride 0.0.87 or older, `awaitResult` can fail on any promise. `.then` the value into an atom, and read the atom in a second evaluation.

### Shell and services

- A TCP check against a tunnel's local end succeeds whether or not the service behind it answers. Check with a request.
- A JVM that loads the desktop graphics on macOS, for example to make a PDF, shows up in the Dock and takes focus, unless it runs with `-Djava.awt.headless=true`. Set it in every JVM a task or an agent starts.
- A JVM that is out of heap hangs evaluations without output while the process sits at several hundred percent CPU. `jstat -gcutil <pid>` shows the old generation full and a full GC every few seconds. A restart is the only help.

### The REPL

- A process restart drops everything defined from the REPL: helpers, scratch namespaces, inline defs and mocks.
- Anything taken from a running system, such as a connection or a client, is stale after the system restarts. Read it from the system again.
- Reloading a library namespace that defines the types a held config contains, such as a `require ... :reload` that names `integrant.core`, makes the held config's values a different class. Integrant then sees its refs as plain maps. Read the config again with `set-prep!` and `prep`, without touching the running system.
- In shadow-cljs, a `require` evaluated in `cljs.user` can keep the next page reload from starting the REPL. Agents evaluate in a namespace of their own, and the fix when it has happened is a restart of the build's watch: the **shadow-cljs** skill, "Evaluate in a namespace of your own". The agent contract says who restarts the watch, and the human reloads their page after it.

### Agents in the workspace

- In Claude Code, a `cd` into a folder within the session's folders moves the working folder for the rest of the session. Use absolute paths and `git -C`.
- A project `.mcp.json` that names a window's port file breaks when the window id changes, and a new window gets a new id. Every new session then times out on Backseat Driver and Joyride. A project entry with the same name as a user-level server also overrides it. Configure the servers once, in the user-level config, with the wrapper and no port file, so each session reaches the window it runs in (the **backseat-driver** skill, "Connecting an agent over MCP").
- When the MCP servers didn't connect, `bb mcp` in `~/.config/vscode-mcp/registry` reaches a window's servers without them.
- An agent running as an extension in a window that reloads ends with the window: [extension-development.md](extension-development.md), "Where things live, and what a restart takes".
