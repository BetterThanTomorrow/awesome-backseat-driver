# A project's VS Code part for worktrees

A project's VS Code part starts and stops its worktrees. It is one Joyride namespace in the project's `.joyride/src`, plus a few static VS Code tasks that call it. The worktree commands do the file and git work: preparing a checkout, checking a name, stopping processes, and answering for names and ports. The Joyride namespace does what only VS Code can: run processes as tasks, show pickers and progress, and connect Calva. The excerpts come from a version used every day, by a human and by agents. `;; PROJECT:` marks every place a project fills in its own values. The commands are written `bb worktree`, as a project on the git dep runs them. A project that reaches them through bbg runs `bbg worktree` instead, in the excerpts' `exec+` calls too.

The **joyride** skill, which comes with Joyride, covers Joyride's REPL, its namespaces and the VS Code API these excerpts use.

The flow of a start: check whether the name can take the ref, then end what runs for that worktree, then prepare the checkout, then start its processes, then wait until they listen, then connect Calva. Each step reports to a progress notification and to an atom agents can read.

## 1. Static tasks reach Joyride through command inputs

VS Code tasks are static, so the human's entry points are tasks whose command echoes a command input, and the input runs Joyride code.

```json
{"id": "worktreeStart", "type": "command", "command": "joyride.runCode",
 "args": "(require '[worktrees] :reload) (worktrees/start-worktree!) \"ok\""}

{"label": "worktree: start", "type": "shell",
 "command": "echo ${input:worktreeStart}", "problemMatcher": [],
 "presentation": {"reveal": "silent", "close": true, "panel": "shared", "showReuseMessage": false}}
```

Why: there's no other way to put a Joyride function in the task list. `:reload` makes edits to the namespace take effect without restarting anything. The task's terminal only shows the echo, so it closes silently. A project with a control has four of these: start and stop for worktrees, and start and stop for the control. Without one, two.

## 2. Processes run as tasks created from the API, named per worktree

```clojure
(defn shell-task
  "Returns a VS Code task named `label`. With `args`, each argument is quoted for the shell; else `command` is a shell command line."
  [{:keys [label cwd command args env background? reveal source close?]}]
  (let [source (or source "worktrees")
        options (clj->js (cond-> {:cwd cwd} env (assoc :env env)))
        execution (if args
                    (vscode/ShellExecution. (first args) (clj->js (map str (rest args))) options)
                    (vscode/ShellExecution. command options))
        task (vscode/Task. #js {:type "shell" :label label}
                           vscode/TaskScope.Workspace label source execution)]
    (set! (.-isBackground task) (boolean background?))
    (set! (.-presentationOptions task)
          #js {:reveal (or reveal vscode/TaskRevealKind.Always)
               :panel vscode/TaskPanelKind.Dedicated
               :group source
               :close (boolean close?)})
    task))

(defn- labels [name]
  {:prepare (str "worktree prepare: " name)
   :repl (str "worktree repl: " name)            ;; PROJECT: one label per process the worktree runs
   :runtime-page (str "worktree runtime page: " name)
   :stop (str "worktree stop: " name)})

(defn run-to-end+
  "Runs `task` and returns a promise of its exit code."
  [task]
  (js/Promise.
   (fn [resolve reject]
     (let [!sub (atom nil)]
       (reset! !sub (vscode/tasks.onDidEndTaskProcess
                     (fn [e]
                       (when (= (.-name task) (.. e -execution -task -name))
                         (.dispose @!sub)
                         (resolve (.-exitCode e))))))
       (-> (vscode/tasks.executeTask task)
           (.catch (fn [e] (.dispose @!sub) (reject e))))))))

(defn terminate-tasks! [labels]
  (doseq [label labels
          execution (filter #(= label (some-> % .-task .-name)) (.-taskExecutions vscode/tasks))]
    (.terminate execution)))
```

Why: VS Code runs a task with a given label only once at a time, so every label carries the worktree's name, and two worktrees' processes don't collide. Tasks are found and ended again by label. Prefer `args` to `command`: each argument gets quoted, so EDN and `-e` forms don't need hand-written nested quoting. Tasks created from the API are blind. They can name a problem matcher but not define one, and neither Joyride nor an agent can read their terminal output. So whether a process is ready is decided from outside, as in section 5, and the prepare step's success comes from its exit code.

## 3. The start order

```clojure
(defn ^:async start-steps!
  [{:worktree/keys [name] :as worktree} progress]
  #_{:clj-kondo/ignore [:redundant-do]}
  (do ;; the do makes every await count in SCI, see below
    (let [problem (str/trim (await (exec+ "bb" (into ["worktree" "check"] (prepare-args worktree)) (project-dir))))]
      (when (seq problem)
        (throw (js/Error. problem))))
    (.report progress #js {:message "stopping what runs"})
    (await (end-tasks+ name))
    (.report progress #js {:message "preparing the checkout"})
    (let [exit-code (await (run-to-end+ (prepare-task worktree)))]
      (when-not (zero? exit-code)
        (throw (js/Error. (str "Preparing failed. The terminal \"" (:prepare (labels name)) "\" says why.")))))
    (let [port (await (worktree-port+ name))]                    ;; asks `bb worktree port <port-name> --worktree <name>`
      (.report progress #js {:message "starting the JVM"})       ;; PROJECT: the processes a worktree runs
      (await (vscode/tasks.executeTask (repl-task name port)))
      (await (wait-for+ "the nREPL server"
                        #(if-let [nrepl (nrepl-port name)] (port-listening?+ nrepl) false)
                        (* 5 60 1000)))                         ;; PROJECT: how long the processes take to start
      (await (connect-through-runtime-page+ name port progress)))
    :ok))

(defn- end-tasks+ [name]
  (let [{:keys [repl runtime-page]} (labels name)]
    (-> (disconnect+ name)
        (.then (fn [_]
                 (terminate-tasks! [repl runtime-page])
                 (sleep+ 1000))))))
```

Joyride runs SCI, where an `^:async` function waits only for the `await`s in its last body form, as the **clojure** skill, in the clojure plugin, says in `references/runtime-patterns.md`. So the body of every `^:async` function here with more than one form goes in a `do`, with `#_{:clj-kondo/ignore [:redundant-do]}`, since clj-kondo calls that `do` redundant. Without it, a stop resolves before the processes have ended, and a start prepares while the old tasks still run.

Why: the check comes first, so a start that's going to be refused stops nothing. A refused or failed start must leave the other running worktrees alone. Calva is disconnected before its processes are ended, so it doesn't spend time reconnecting to a dying server. Prepare runs as a visible task, so when it fails, git's or npm's reason is in a terminal the human can read, and the error message names that terminal.

## 4. Messages are shown outside the awaited steps

```clojure
(defonce !starts (atom {}))

(defn start!
  [{:worktree/keys [name] :as worktree}]
  (swap! !starts assoc name {:start/status :starting})
  (vscode/window.withProgress
   #js {:location vscode/ProgressLocation.Notification :title (str "Worktree " name)}
   (fn [progress]
     (let [reporter #js {:report (fn [m]
                                   (swap! !starts assoc-in [name :start/step] (.-message m))
                                   (.report progress m))}]
       (-> (start-steps! worktree reporter)
           (.then (fn [result]
                    (swap! !starts assoc name {:start/status :running :start/port ...})
                    (vscode/window.showInformationMessage (str "Worktree " name " runs on ..."))
                    result))
           (.catch (fn [e]
                     (swap! !starts assoc name {:start/status :failed :start/error (.-message e)})
                     (vscode/window.showErrorMessage (str "Worktree " name ": " (.-message e)))
                     nil)))))))
```

Why: this is a trap that has cost a commit before. `showInformationMessage` returns a promise that resolves when the human closes the message. Inside an `^:async` function, awaiting it, even indirectly, keeps the whole start from finishing until someone clicks. So the messages go in a plain promise chain outside the async steps, and nobody awaits them. The progress reporter also writes each step into `!starts`, which is what agents read.

## 5. Readiness is checked from outside

```clojure
(defn wait-for+
  "Polls `pred+` every second until it is truthy. Rejects after `timeout-ms`."
  [what pred+ timeout-ms]
  (let [deadline (+ (js/Date.now) timeout-ms)
        poll (fn poll []
               (-> (js/Promise.resolve (pred+))
                   (.then (fn [ok?]
                            (cond
                              ok? true
                              (> (js/Date.now) deadline) (throw (js/Error. (str "Gave up waiting for " what)))
                              :else (.then (sleep+ 1000) poll))))))]
    (poll)))

(defn port-listening?+ [port]
  (js/Promise.
   (fn [resolve]
     (let [socket (net/connect #js {:host "127.0.0.1" :port port})]
       (.on socket "connect" (fn [] (.destroy socket) (resolve true)))
       (.on socket "error" (fn [_] (resolve false)))))))
```

Why: the tasks are blind (section 2), so a process is ready when its port answers. For an nREPL server that writes `.nrepl-port`, the check waits for the file and then for the port. When a worktree runs several servers, or servers on ports the commands hand out, wait on each of the worktree's ports from `bb worktree port` instead, since several servers in one folder may each write `.nrepl-port`.

## 6. An agent API that returns at once

```clojure
(defn start-status [name] (get @!starts name))

(defn ^:async start-unless-running! [{:worktree/keys [name] :as worktree}]
  (if (await (running?+ name))
    {:start/status :already-running}
    (do (start! worktree)
        (start-status name))))

(defn start-branch!
  ([branch] (start-branch! branch {}))
  ([branch {:keys [new-branch?]}]
   (start-unless-running! {:worktree/ref branch
                           :worktree/name (await (worktree-name+ branch))   ;; asks `bb worktree name <branch>`
                           :worktree/new-branch? (boolean new-branch?)})))
```

Why: a start takes minutes, and VS Code notifications don't reach an agent. Agents call `start-branch!` through Joyride's MCP server, get `:starting` back at once, and poll `start-status` about once a minute. A worktree that already runs is left alone, since another agent or the human may be working in it.

## 7. Connecting Calva under the worktree's name

```clojure
(defn- worktree-dir [name]
  (path/join (project-dir) "worktrees" name))                          ;; PROJECT: the main checkout's folder and :worktree/dir

(defn- connect! [name port]
  (vscode/commands.executeCommand
   "calva.connect"
   (clj->js {:host "localhost"
             :port port
             :connectSequence {:name name
                               :projectType "deps.edn"                  ;; PROJECT
                               :cljsType "shadow-cljs"                  ;; PROJECT
                               :projectRootPath [(worktree-dir name)]   ;; PROJECT: the worktree's folder, absolute
                               :autoSelectForConnect true
                               :menuSelections {:cljAliases ["dev" "test"]          ;; PROJECT
                                                :cljsLaunchBuilds ["app"]           ;; PROJECT
                                                :cljsDefaultBuild "app"}            ;; PROJECT
                               :afterPrimaryReplConnectedCode ["..."]               ;; PROJECT, optional
                               :replSessionNames {:primary (str name "-clj")
                                                  :secondary (str name "-cljs")}
                               :replSessionFilePatterns {:primary ["*.clj" "*.cljc" "*.edn"]
                                                         :secondary ["*.cljs"]}}})))

(defn- disconnect+ [name]
  (if-let [connection (some #(when (some #{(str name "-clj")} (.-replSessionKeys %)) %)
                            (some-> (calva-repl) .listConnections))]
    (vscode/commands.executeCommand "calva.disconnect" #js {:clientKey (.-clientKey connection)})
    (js/Promise.resolve nil)))
```

Why: the session names carry the worktree's name, so agents and the human always know which checkout an evaluation goes to, and the main checkout's sessions are never touched. Name them `<worktree>-<the main checkout's session name>`, so the main checkout's session names map to the worktree's by a prefix. `projectRootPath` is the worktree's absolute folder, since a relative path resolves against the first workspace folder, which in a multi-root workspace may not be the project's. A connection is found again through Calva's API by its session keys. A project with several REPLs per worktree, such as a Babashka nREPL beside a Squint one, makes one connect per REPL, each with its own session names.

`replSessionFilePatterns` together with `projectRootPath` route evaluations from the worktree's files to its own sessions. A worktree in the in-project layout sits inside the main checkout's root, so the main checkout's sessions match its files too. Calva picks the session this way: first by tier (patterns that always claim a file, then patterns that are a fallback for it, then the catch-all of each connection's root), then, within a tier, the pattern with the most literal folders in its path, then the earlier connection. A worktree's patterns are its root plus the file pattern, two folders deeper than the main checkout's, so they win, as long as the worktree's sequence gives the same file patterns in the same tiers as the main checkout's does. A pattern starting with `**/` isn't tied to a root, so in the worktree's sequence drop the `**/`: `**/*.bb` becomes `*.bb`. Calva then roots it at the worktree, and it outscores the main checkout's pattern in the same tier.

### Several REPLs per worktree

A worktree that runs several REPL servers, such as a Babashka nREPL beside a Squint one, makes one Calva connection per server. Start from the project's own `calva.replConnectSequences` in its workspace settings, which already connect to the main checkout, and for each one:

- Keep its `projectType`, menu selections and file patterns.
- Set `projectRootPath` to the worktree's absolute folder.
- Name its sessions with the worktree's name as a prefix, such as `x-babashka-repl` beside the main checkout's `babashka-repl`.
- Pass the port from `bb worktree port <port-name> --worktree <name>`, rather than having Calva read a port file.

Several processes and no `.nrepl-port` to go by fit two tables, which keep the rest of the namespace short. A keyword in a process's arguments is replaced with the worktree's port of that name:

```clojure
(def processes                                                          ;; PROJECT
  [{:process/label "Squint Watch" :process/args ["bb" "watch"]}
   {:process/label "Squint REPL" :process/args ["bb" "squint-nrepl" :squint-nrepl]}
   {:process/label "Babashka REPL" :process/args ["bb" "nrepl-server" :bb-nrepl]}])

(def repls                                                              ;; PROJECT
  [{:repl/port :squint-nrepl :repl/project-type "squint" :repl/session "squint-repl"}
   {:repl/port :bb-nrepl :repl/project-type "babashka" :repl/session "babashka-repl"}])
```

The task labels, the ports to wait on, the connects and the session keys then all come from these tables. `disconnect+` finds a worktree's connections by any of its session keys and disconnects each. When the project already has a Joyride script that connects its REPLs, extend that script with the worktree's name and ports rather than writing a second one.

## 8. Connecting through a runtime page (shadow-cljs only)

```clojure
(defn- connect-through-runtime-page+ [name port progress]
  (let [!failure (atom nil)
        report! (fn [message] (.report progress #js {:message message}))]
    (report! "opening the runtime page")
    (-> (vscode/tasks.executeTask (runtime-page-task name port))
        (.then (fn [_]
                 (report! "asking Calva to connect")
                 (-> (connect! name (nrepl-port name))
                     (.catch (fn [e] (reset! !failure e))))
                 (report! "waiting for Calva's sessions")
                 (wait-for+ "the Calva connection"
                            #(if-let [e @!failure] (throw e) (connected? name))
                            (* 3 60 1000))))
        (.finally (fn []
                    (report! "closing the runtime page")
                    (terminate-tasks! [(:runtime-page (labels name))]))))))
```

The runtime page is a small Node script run as a background task, Playwright in headless Chromium:

```js
// PROJECT: where Playwright is found, and the page that loads the build without a login
const { chromium } = require(playwrightPath);
// For each attempt: load the page and wait for the console to say /shadow-cljs: .*ready/.
// Reload while the first build is still compiling, give up after a limit,
// and close the browser on SIGTERM/SIGINT/SIGHUP.
```

Why: Calva only finishes a shadow-cljs connection when the build has a runtime, and right after a start there's no browser tab. The page closes again as soon as Calva is connected, because shadow-cljs keeps a REPL session on its first runtime until that runtime goes away. A page left open would take the human's evaluations away from their own tab. Waiting for Calva's sessions also checks a failure atom, since `calva.connect` can fail without the wait finding out otherwise. Projects without shadow-cljs skip this section and connect directly.

## 9. A picker that takes typed values and refreshes in the background

```clojure
(defn- pick+
  "Shows a QuickPick of `items`, maps with `:label`, `:description` and `:data`, and returns a promise of the chosen item's `:data`, or nil. `typed-item` makes an item of a typed value no item has as its label. `refresh+` returns a promise of new items, shown when it resolves."
  [{:keys [title placeholder items typed-item refresh+]}]
  (js/Promise.
   (fn [resolve]
     (let [qp (vscode/window.createQuickPick)
           !items (atom items)
           !shown (atom [])
           render! (fn []
                     (let [value (str/trim (.-value qp))
                           typed (when (and typed-item (seq value)
                                            (not-any? #(= value (:label %)) @!items))
                                   [(typed-item value)])
                           shown (vec (concat typed @!items))]
                       (reset! !shown shown)
                       (set! (.-items qp) (->quick-pick-items shown))))]
       (set! (.-title qp) title)
       (set! (.-placeholder qp) placeholder)
       (set! (.-matchOnDescription qp) true)
       (.onDidChangeValue qp (fn [_] (render!)))
       (.onDidAccept qp (fn []
                          (let [label (some-> (first (.-selectedItems qp)) .-label)]
                            (resolve (:data (some #(when (= label (:label %)) %) @!shown)))
                            (.hide qp))))
       (.onDidHide qp (fn [] (resolve nil) (.dispose qp)))
       (render!)
       (.show qp)
       (when refresh+
         (set! (.-busy qp) true)
         (-> (refresh+)
             (.then (fn [items] (reset! !items items) (render!)))
             (.catch (fn [_] nil))
             (.finally (fn [] (set! (.-busy qp) false)))))))))

(defn- fetch-then+ [items-fn+]
  (-> (exec+ "git" ["fetch" remote] source-dir)   ;; PROJECT: the remote and the source checkout
      (.catch (fn [_] nil))
      (.then (fn [_] (items-fn+)))))
```

Why: `createQuickPick` rather than `showQuickPick`, because the human has to be able to type a value no item has, such as a new branch name or a ref, and see what it will do ("new branch from <current>, in the worktree <name>"). The list shows at once from local refs. `git fetch` runs behind it while the picker shows as busy, and the items are replaced when the fetch is done, so a slow connection doesn't hold the human up. The items come from `bb worktree items worktree|control|running`, so the rules for which branches are listed live once, in tested code.

## 10. Ask the commands, don't read their files

The commands print text, so a port from `bb worktree port` is a string until the VS Code part parses it, which it does before comparing or storing it.

Names, ports and the picker data come from `bb worktree name <branch>`, `bb worktree items ...` and `bb worktree port <port-name> --worktree <name>`, and the check and prepare go through `bb worktree check|prepare`. Whether a worktree runs comes from `:worktree/running?` in `items`, or from the exit code of `bb worktree running <name>`, 0 when it runs, 1 when it doesn't and 2 when there's no such worktree, which also answers for the control, so the picker, the start and the stop agree with the commands' rule. Why: a VS Code part that reads the registry or defines the naming rule itself keeps a contract in two languages, and drifts from the commands. The one thing Joyride still reads itself is a worktree's `.nrepl-port`, since that file belongs to the running process rather than to the commands.

## 11. Stopping

```clojure
(defn ^:async stop! [name]
  #_{:clj-kondo/ignore [:redundant-do]}
  (do ;; the do makes every await count
    (await (end-tasks+ name))
    (await (run-to-end+ (stop-task name)))       ;; runs `bb worktree stop <name>`
    (await (wait-for+ "the processes to stop" #(.then (running?+ name) not) (* 60 1000)))
    :ok))
```

Why: it resolves only once the port no longer answers, so a start right after a stop finds the worktree stopped. `bb worktree stop` ends a process only when its working folder is that worktree, so it never ends the main checkout's process by mistake.

## What a project fills in

The processes a worktree runs, and their commands, environment and ports. The worktree's absolute folder (`projectRootPath`). The Calva connect sequence or sequences, with project type, aliases, builds and after-connect code. Whether a runtime page is needed, which page it opens, and where Playwright is. The timeouts. The remote and the source checkout for the fetch. The picker titles. Whether there's a control, and so its two extra tasks and its ref picker.
