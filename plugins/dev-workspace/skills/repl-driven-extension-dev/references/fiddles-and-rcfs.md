# Fiddles and Rich Comment Forms

The shared bench. The human evaluates from these files. The agent lands verified forms here.

## Where they live

Work in the extension host goes in a fiddle in the extension repo, in a namespace named `fiddles.<topic>`. Work about the test project's own code goes in an RCF in that project's source. Work on the test project that is reached only through the extension's hop stays in the extension host's fiddle, since the hop is code that runs in the extension host.

One topic per file. Create a fiddle when the topic has none. Split a new file when a second topic appears.

The project's agent docs name its fiddle folder and its benches, such as a first-footing fiddle.

## RCF shape

```clojure
(ns fiddles.topic-name
  (:require ["vscode" :as vscode]
            [my-extension.db :as db]))

(comment
  (do
    (def ext (.getExtension vscode/extensions "publisher.extension-id"))
    (def api (.-exports ext)))

  ;; independently evaluable forms

  :rcf)
```

Setup `def`s (the extension, its API, modules) sit at the top of the RCF. Forms after that are independently evaluable: the human evaluates them one at a time from the file. The wrapper is `(comment ... :rcf)`.

Promise hop: stash on the promise, then a later form that reads the def. Calva's hop: [calling-the-inner-repl.md](calling-the-inner-repl.md).

## Notes in a fiddle

The human and the agent leave each other notes as comments, each starting with a marker. The project's agent docs, or the human, say which markers they use.

- The human's marker, such as their name followed by a colon: the human left a note. Read it, act on it, fold the insight into the form or the project's agent docs, then remove the comment.
- The agent's marker, such as `;Copilot:` or `;Claude:`: the agent's own notes and open questions. Remove them when resolved.

## Tending

The setup stays at the top of the RCF, and every form after it can be evaluated on its own. A result comment, `;; =>`, goes under a form when it helps the human see what last worked. Probes that no longer teach anything are replaced or removed. When a file grows a second topic, the second topic gets a fiddle of its own.

Edits to the Clojure forms are structural, with Backseat Driver's `clojure_edit_files`, or the `clojure-editor` agent from the clojure-editor plugin. When the hop changes, the project's agent docs and the fiddle both get the new form.
