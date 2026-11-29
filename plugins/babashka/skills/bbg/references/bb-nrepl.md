# bb-nrepl: a Babashka REPL that Calva finds

`bb-nrepl` starts a Babashka nREPL server, on a free port or the one given, and writes the port to `bb/.nrepl-port` in the folder it runs in. That is where Calva's Babashka project type looks for the port, so Calva's connect finds the REPL without asking. bb's own `bb nrepl-server` writes no port file. When the server stops, from Ctrl-C or a `kill`, the port file is deleted, and the empty `bb` folder stays.

The task is for a Babashka REPL that something other than Calva starts: a terminal, a VS Code task, or a script that starts a dev environment. With Calva's jack-in, Calva starts bb itself and knows the port.

## Through bbg, or in a project

Run through bbg, the REPL has bbg's classpath, its `:paths`, deps and pods, in whatever folder it runs. Started in bbg's own folder, it is the REPL for working on bbg. A project's `bb.edn` is ignored, so for a REPL with the project's classpath, copy the module into the project's `scripts/` and the task into its `bb.edn`, and run `bb bb-nrepl` there.

## The module

`scripts/bb_nrepl.clj`:

```clojure
(ns bb-nrepl
  (:require [babashka.cli :as cli]
            [babashka.fs :as fs]
            [babashka.nrepl.server :as srv]))

(def cli-spec
  {:spec {:port {:coerce :long :alias :p
                 :desc "Port number (0 for random, default: 0)"}
          :help {:coerce :boolean :alias :h
                 :desc "Show this help"}}})

(defn- help-text []
  (str "Usage: bbg bb-nrepl [options]\n\n"
       "Start a Babashka nREPL server and write port to ./bb/.nrepl-port\n\n"
       "Options:\n"
       (cli/format-opts cli-spec)))

(defn start! [opts]
  (if (:help opts)
    (println (help-text))
    (let [port (or (:port opts) 0)
          {:keys [socket]} (srv/start-server! {:host "localhost" :port port})
          actual-port (.getLocalPort socket)
          port-file (str (fs/file "bb" ".nrepl-port"))]
      (fs/create-dirs "bb")
      (spit port-file (str actual-port))
      (println (str "bb nREPL server started on port " actual-port))
      (println (str "Port written to " port-file))
      (-> (Runtime/getRuntime)
          (.addShutdownHook
           (Thread. (fn [] (fs/delete-if-exists port-file)))))
      (deref (promise)))))
```

`bb/.nrepl-port` is relative, so it lands in the folder the task was called from. `(deref (promise))` keeps the server running until the process ends.

## The task

In `bb.edn`, the module goes in the top-level `:requires`, next to `babashka.cli`, and the task goes in `:tasks`:

```clojure
  bb-nrepl {:doc "Start bb nREPL server [--port <n>]"
            :task (bb-nrepl/start! (cli/parse-opts *command-line-args*
                                                   bb-nrepl/cli-spec))}
```

In a bbg, add `"bb-nrepl" bb-nrepl/cli-spec` to `-bbg:task-options`, so tab completion offers `--port` and `--help`.

## Using it

```sh
bbg bb-nrepl              # a free port
bbg bb-nrepl --port 1667
```

It prints:

```text
Started nREPL server at 127.0.0.1:52634
bb nREPL server started on port 52634
Port written to bb/.nrepl-port
```

Then connect with Calva's connect command, choosing the Babashka project type, in the folder where the server runs. A `.nrepl-port` line in the folder's `.gitignore` keeps the port file out of git.
