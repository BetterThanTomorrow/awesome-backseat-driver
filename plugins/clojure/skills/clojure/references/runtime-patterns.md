# Runtime-Specific Patterns

Patterns that vary by Clojure runtime or require extended examples beyond the core skill.

## Awaiting Promises

ClojureScript, SCI and Squint await a promise the same way: mark the function `^:async`, and write `(await expr)` inside it. An async function returns a promise. Identify the runtime and its version before writing async code, since the details differ:

| Runtime | Await | Async function | Since |
|---|---|---|---|
| ClojureScript | `(await expr)`, from `cljs.core`, with no require | `(defn ^:async f [x] ...)`, `(^:async fn [x] ...)`, `(fn ^:async f [x] ...)` | 1.12.145 |
| SCI: Scittle, Epupp, Joyride, nbb | `(await expr)` | `(defn ^:async f [x] ...)`, `(^:async fn [x] ...)` | SCI 0.12.51 |
| Squint | `(await expr)`. `js-await` and `js/await` are older spellings that still work | `(defn ^:async f [x] ...)`, `(^:async fn [x] ...)`, `(fn ^:async f [x] ...)` | 0.11.187 documents `await` |
| ClojureScript before 1.12.145, with shadow-cljs | `(js-await [x promise] body)`, a macro | None | |
| Any ClojureScript | `(<p! promise)`, inside `(go ...)` | None | core.async |

- **Where `await` works.** In the async function's own body: in `let` bindings, `if`, `when` and `cond`, `loop`/`recur`, `doseq` and `try`/`catch`. A `doseq` awaits each item in turn, in all three runtimes.
- **SCI awaits only in the last body form.** In SCI, an `^:async` function with several body forms waits only for the `await`s in its last form: `(defn ^:async f [] (await (sleep 300)) :ok)` resolves at once. Put such a body in a `do`, and every `await` in it counts. ClojureScript and Squint compile to JavaScript async functions, and await in every body form.
- **A nested `fn` is a function of its own.** An `fn` inside an async function needs its own marker before `await` works in it: `(mapv (^:async fn [p] (await p)) ps)` gives a vector of promises, for `js/Promise.all`. Put the marker on the `fn` symbol, which works in all three. A marker on the argument vector, `(fn ^:async [x] ...)`, makes no async function anywhere.
- **Outside an async function.** ClojureScript fails to compile with "await can only be used in async contexts", and SCI with "Unable to resolve symbol: await". Squint compiles `await` at the top level of a module to JavaScript's top-level `await`. In a function that isn't async, it gives a module that fails to load with "SyntaxError: Unexpected reserved word".
- **`js-await`.** In Squint it is the older spelling of `await`. SCI doesn't resolve it: "Unable to resolve symbol: js-await". shadow-cljs's `js-await` is a different thing, a macro that takes a binding vector.
- **On the JVM.** JVM Clojure and Babashka have no promises to await. There, `await` is `clojure.core/await`, which blocks until an agent's actions are done, and `^:async` is ignored, so code written for a JavaScript runtime can compile in Babashka and fail when it runs. Use futures, threads or `core.async`.

### ClojureScript 1.12.145 and later

`await` comes with `cljs.core`. With shadow-cljs, the ClojureScript version is the one the build compiles with, which shadow-cljs brings unless the project pins its own. `*clojurescript-version*` in the build's REPL says which it is.

```clojure
(defn ^:async load-all! [urls]
  (loop [remaining urls
         results []]
    (if (seq remaining)
      (recur (rest remaining)
             (conj results (await (fetch-json (first remaining)))))
      results)))
```

### shadow-cljs's `js-await`, before 1.12.145

`(:require [shadow.cljs.modern :refer [js-await]])`. It expands to `.then` and `.catch` chains, not to a native async function, and binds the result like `let`:

```clojure
(js-await [result (fetch-json url)]
  (use-result result)
  (catch e
    (handle-error e)))
```

### promesa

In a ClojureScript project that uses promesa, avoid a synchronous `loop`/`recur` around promises. Use promise-aware structures:

```clojure
;; p/loop for straightforward iteration
(p/loop [items remaining-items]
  (if (empty? items)
    "Done!"
    (p/let [_ (async-operation (first items))]
      (p/recur (rest items)))))

;; p/reduce when folding over items sequentially
(p/reduce (fn [acc item]
            (p/let [result (async-operation item)]
              (conj acc result)))
          []
          remaining-items)
```

### SCI (Scittle/Epupp, Joyride, nbb)

```clojure
(defn ^:async fetch-data! [url]
  (do
    (log! "fetching" url)
    (let [response (await (js/fetch url))
          data (await (.json response))]
      (js->clj data :keywordize-keys true))))
```

### Squint

The same as ClojureScript, apart from what Squint does with data. Squint code from before 0.11.187 often spells it `js-await`.

```clojure
(defn ^:async process-items! [items]
  (doseq [item items]
    (await (handle-item! item))))
```

## Reading from stdin

Feed stdin-reading functions from the REPL with `with-in-str`, or pass the data as an argument. A connected REPL (nREPL, Calva, Backseat Driver eval) has no usable process stdin. `read-line`, `slurp` of `*in*`, helpers that read `*in*`, and CLI `--args -` hang or time out. Babashka nREPL is the same. If the REPL is already blocked on stdin, ask the human to restart it.

```clojure
(defn greet []
  (str "hello, " (read-line)))

(with-in-str "Ada\n"
  (greet))
;; => "hello, Ada"
```

`with-in-str` rebinds `*in*`. TTY checks that look at `System/console` still see the process console, so test stdin through `*in*`, not the process TTY.

## Rich Comment Form Examples

RCFs document validated REPL work in files. They are not evaluated on load.

```clojure
(defn process-user-data
  "Processes user data with validation"
  [{:user/keys [name email] :as user-data}]
  ;; implementation
  )

(comment
  ;; Basic usage
  (process-user-data {:user/name "John" :user/email "john@example.com"})

  ;; Edge case - missing email
  (process-user-data {:user/name "Jane"})

  ;; Integration example
  (->> users
       (map process-user-data)
       (filter :valid?))

  :rcf)
```

## SQL Result Keys with Spaces

SQL column names with spaces become keywords with spaces in next.jdbc results. Access with `get` and dynamically constructed keywords:

```clojure
(get result (keyword "Create Table"))
```
