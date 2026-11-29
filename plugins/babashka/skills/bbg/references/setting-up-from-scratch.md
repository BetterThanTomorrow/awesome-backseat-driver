# Setting up bbg from scratch

These steps build a bbg in `~/.config/bbg`, on macOS or Linux with `bb` and `git` on the PATH. When they are done, the human has a `bbg` command with one task, its test, tab completion for zsh, and a git repo. Ask the human before changing their shell profile in steps 2 and 4, and for the remote in step 6.

## 1. The folder

```sh
mkdir -p ~/.config/bbg/scripts ~/.config/bbg/test
```

## 2. The wrapper and its link on the PATH

The wrapper, `~/.config/bbg/bbg`:

```bash
#!/usr/bin/env bash

exec bb --config ~/.config/bbg/bb.edn "$@"
```

`exec` makes bb take over the wrapper's process, so a signal sent to a `bbg` process, such as a `kill` of a long-running task, reaches bb. Without it, the kill ends only the shell, and bb keeps running.

Make it executable, and link it from a folder on the PATH:

```sh
chmod +x ~/.config/bbg/bbg
mkdir -p ~/bin
ln -sf ~/.config/bbg/bbg ~/bin/bbg
command -v bbg
```

When `command -v bbg` prints nothing, `~/bin` isn't on the PATH. Add `export PATH="$HOME/bin:$PATH"` to the shell's profile, such as `~/.zshrc`, and open a new terminal. Any folder on the PATH works for the link.

## 3. The first task and its module

The first task is a small one, so the wiring can be checked on its own: `bbg path` lists the folders on the PATH, and marks the ones that are missing or repeated. When the human has a first task of their own in mind, build that one the same way instead.

`~/.config/bbg/bb.edn`:

```clojure
{:paths ["scripts" "test"]
 :tasks
 {:requires ([babashka.cli :as cli]
             [path-entries])

  path {:doc "List the folders on the PATH, marking missing and repeated ones [--problems]"
        :task (path-entries/print! (cli/parse-opts *command-line-args*
                                                   path-entries/cli-spec))}}}
```

`~/.config/bbg/scripts/path_entries.clj`:

```clojure
(ns path-entries
  (:require [babashka.fs :as fs]
            [clojure.string :as string]))

(def cli-spec
  {:spec {:problems {:coerce :boolean
                     :desc "Only the missing and repeated folders"}}})

(defn entries
  "Returns the folders in the PATH string `path`, in order, each with whether `exists?` misses it and whether an earlier entry has it."
  [path exists?]
  (let [dirs (string/split path (re-pattern (java.util.regex.Pattern/quote fs/path-separator)))]
    (map-indexed (fn [i dir]
                   {:path/dir dir
                    :path/missing? (not (exists? dir))
                    :path/repeated? (boolean (some #{dir} (take i dirs)))})
                 dirs)))

(defn print!
  "Prints the folders on the PATH, one per line, marking the missing and repeated ones."
  [{:keys [problems]}]
  (doseq [{:path/keys [dir missing? repeated?]} (entries (System/getenv "PATH") fs/directory?)
          :when (or (not problems) missing? repeated?)]
    (println (str dir
                  (when missing? "  (missing)")
                  (when repeated? "  (repeated)")))))
```

Check it from another folder:

```sh
cd /
bbg tasks
bbg path --problems
```

`bbg tasks` lists `path`, and `bbg path` runs in the folder it was called from, with bbg's `scripts/` on the classpath.

## 4. Tab completion

Tab completion lists the tasks, and a task's options from its module's `cli-spec`. A hidden task prints those options. Add it to `:tasks` in `bb.edn`, with a line in its map for each task that takes options:

```clojure
  -bbg:task-options {:doc "Print a task's options, for tab completion"
                     :task (let [cli-specs {"path" path-entries/cli-spec}
                                 {:keys [spec coerce]} (get cli-specs (first *command-line-args*))]
                             (doseq [opt (keys (or spec coerce))]
                               (println (str "--" (name opt)))))}
```

It is the tab completion pattern of the babashka-tasks skill, in this plugin, which says why it reads both shapes of a `cli-spec`.

`~/.config/bbg/completions.zsh`:

```zsh
_bbg() {
    if (( CURRENT == 2 )); then
        local tasks=(`bbg tasks | tail -n +3 | cut -f1 -d ' '`)
        compadd -a tasks
    else
        local task="${words[2]}"
        local opts=(`bbg -bbg:task-options "$task"`)
        if (( ${#opts} )); then
            compadd -a opts
        fi
    fi
}
compdef _bbg bbg
```

Source it in `~/.zshrc`, after `compinit`:

```sh
source ~/.config/bbg/completions.zsh
```

Check that `bbg -bbg:task-options path` prints `--problems`. Another shell needs a completion script of its own, built on the same two commands.

## 5. The test and watch tasks

The test, `~/.config/bbg/test/path_entries_test.clj`:

```clojure
(ns path-entries-test
  (:require [babashka.fs :as fs]
            [clojure.string :as string]
            [clojure.test :refer [deftest is]]
            [path-entries]))

(deftest entries-marks-missing-and-repeated-folders
  (is (= [{:path/dir "/a" :path/missing? false :path/repeated? false}
          {:path/dir "/b" :path/missing? true :path/repeated? false}
          {:path/dir "/a" :path/missing? false :path/repeated? true}]
         (path-entries/entries (string/join fs/path-separator ["/a" "/b" "/a"])
                               #{"/a"}))
      "Only /a exists, and the second /a repeats the first"))
```

The watch module, `~/.config/bbg/scripts/watch.clj`, runs a command again when a file changes. It uses the fswatcher pod:

```clojure
(ns watch
  (:require [babashka.process :as p]
            [clojure.string :as string]
            [pod.babashka.fswatcher :as fw])
  (:import [java.util.concurrent LinkedBlockingQueue]))

(defn- run-command! [label cmd]
  (println (str "\n[RUN] " label))
  (flush)
  (let [{:keys [exit]} (p/shell {:continue true} cmd)]
    (println (if (zero? exit)
               (str "[PASS] " label)
               (str "[FAIL] " label " (exit " exit ")")))
    (flush)))

(defn- matches-extensions? [path extensions]
  (some #(string/ends-with? (str path) %) extensions))

(defn watch!
  "Runs `cmd` now, and again when a file with one of the `:extensions` changes in `dirs`, after `:debounce-ms` of quiet."
  [label cmd dirs {:keys [extensions debounce-ms]
                   :or {extensions [".clj"] debounce-ms 300}}]
  (let [trigger (LinkedBlockingQueue.)]
    (future
      (loop []
        (.take trigger)
        (Thread/sleep debounce-ms)
        (.clear trigger)
        (run-command! label cmd)
        (println "Watching for changes...")
        (flush)
        (recur)))
    ;; Every event type counts, since an editor's atomic save may not produce a :write
    (doseq [dir dirs]
      (fw/watch dir
                (fn [event]
                  (when (matches-extensions? (:path event) extensions)
                    (.put trigger :change)))
                {:recursive true}))
    (.put trigger :init)
    (deref (promise))))
```

In `bb.edn`, the pod goes next to `:paths`, and the two tasks go in `:tasks`:

```clojure
 :pods {org.babashka/fswatcher {:version "0.0.7"}}
```

```clojure
  -bbg:test {:doc "Run the tests"
             :requires ([clojure.test :as t]
                        [path-entries-test])
             :task (let [{:keys [fail error]} (t/run-all-tests (re-pattern ".*-test"))]
                     (System/exit (if (zero? (+ fail error)) 0 1)))}

  -bbg:watch {:doc "Run the tests again when scripts/ or test/ change"
              :requires ([watch])
              :task (watch/watch! "Tests" "bb -bbg:test" ["scripts" "test"] {})}
```

A new test namespace goes in `-bbg:test`'s `:requires`, and `run-all-tests` runs every loaded namespace whose name ends in `-test`. `bb.edn` is EDN, which has no regex literal, so the pattern is made with `re-pattern`. `watch` is required by its task alone, so the pod starts only for the watch, not for every `bbg` call.

Both tasks run in bbg's folder, where `bb` finds bbg's `bb.edn` on its own:

```sh
cd ~/.config/bbg
bb -bbg:test
bb -bbg:watch
```

The first run of the watch downloads the pod.

## 6. The git repo

`~/.config/bbg/.gitignore`:

```text
.nrepl-port
.cpcache/
.clj-kondo/.cache/
.lsp/.cache/
```

```sh
cd ~/.config/bbg
git init
git add .
git commit -m "Set up bbg with a path task"
```

To use the same bbg on another machine, add a remote the human chooses, and push. There, the clone goes in `~/.config/bbg`, and step 2's link and PATH make it a command.

## Next

- [bb-nrepl.md](bb-nrepl.md) has a task worth adding early: a Babashka REPL that Calva finds, for REPL work on bbg itself.
- [worktrees.md](worktrees.md) adds the worktree commands to this bbg, as one of its deps.
