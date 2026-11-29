# Calva: calling the inner REPL

The test project often has REPL sessions of its own, which Calva in the dev Extension Host is connected to. From the extension host target, Calva's API reaches them, whatever extension is under development. All of this is ClojureScript evaluated on the extension host target, with its runtime id as `targetRuntimeId`. Calva documents the API in full at [calva.io/api](https://calva.io/api/).

RCF shape and tending: [fiddles-and-rcfs.md](fiddles-and-rcfs.md).

## vscode and the Calva API

In a namespace of your own, the extension host gives you the `vscode` module:

```clojure
(ns fiddles.inner-repl
  (:require ["vscode" :as vscode]))
```

An identity probe, for first footing:

```clojure
(let [ext (.getExtension vscode/extensions "publisher.extension-id")]
  {:extension-id (.-id ext)
   :extension-path (.-extensionPath ext)
   :active? (.-isActive ext)
   :workspace-folders (mapv #(str (.-uri %)) (.-workspaceFolders vscode/workspace))})
```

The extension path says whether the running extension is the repo's or an installed one.

The API, and the test project's sessions:

```clojure
(def calva-v1 (-> (.getExtension vscode/extensions "betterthantomorrow.calva") .-exports .-v1))
(js->clj (.listSessions (.-repl calva-v1)) :keywordize-keys true)
```

## The promise hop

`.evaluate` returns a promise, and an evaluation in the extension host target returns the promise itself, unresolved. Stash the result when it comes, then read it:

```clojure
(-> (.evaluate (.-repl calva-v1)
               "..."
               #js {:ns "user"
                    :sessionKey "clj"
                    :who "your-stable-slug"
                    :description "why"})
    (.then (fn [r]
             (def inner-result (js->clj r :keywordize-keys true))))
    (.catch (fn [e]
              (def inner-result {:error (.-message e)}))))
```

Then evaluate `inner-result` in a later form, in the fiddle.

## The API surface

- The API's keys are `v0` and `v1`. `v1`'s are `repl`, `ranges`, `vscode`, `editor`, `document`, `pprint` and `info`.
- `v1.repl`'s are `evaluate`, `evaluateCode`, `currentSessionKey`, `listConnections`, `listSessions`, `listSessionsAndRuntimes`, `log`, `onOutputLogged` and `onSessionsChanged`.
- Call `evaluate(code, options)`. `evaluateCode(sessionKey, code, ns, output, nReplEvalOptions)` is the older positional form, and deprecated.
- `evaluate`'s options are `sessionKey`, `ns` (default `user`), `output`, `nReplOptions`, `who`, `description` and `targetRuntimeId`.
- `who` values `ui` and `api` are Calva's own, and `evaluate` throws on them. An evaluation without a `who` is logged as `api`. Pick a stable kebab-case slug of your own.
- `evaluate` resolves to a map with `result`, `ns`, `output`, `errorOutput`, `sessionKey`, `who` and `otherWhosSinceLast`, and on failure `error` and `stacktrace`. Shadow sessions also carry `shadowBuild` and `shadowRuntimeId`.
- `log` writes a message into the output log of the Calva it is called on. It doesn't query the log. `onOutputLogged` subscribes to it.
