# Overlay recipes for REPL UI co-exploration

These recipes use plain DOM interop so they stay useful across browser ClojureScript setups. Start simple. If your environment already uses a UI library for in-page tooling, you can adapt the same patterns there.

The examples assume a browser REPL with access to `js/window` and `js/document`. Evaluate the toolkit in a namespace of its own, so it stays apart from the app's code. With shadow-cljs, the **shadow-cljs** skill, in the shadow-cljs plugin, says why that namespace isn't `cljs.user`.

## A small overlay toolkit

This gives you a dedicated overlay root, a cleanup registry, highlights, text bubbles, and rich annotations that are draggable, closable, commentable, and click-to-front. Annotations are slightly translucent (85% opacity) so the underlying UI shows through, numbered and tracked in an atom so you can read back comments the human leaves on the page.

> **SCI compatibility**: This toolkit uses `mousedown`/`mousemove`/`mouseup` rather than pointer events, and keeps its drag listeners in atoms rather than in a `letfn`, so it runs the same in SCI-based REPLs such as Scittle and Epupp, where pointer events may not fire.

```clojure
(ns agent.overlay)

(def overlay-root-id "__repl-ui-coexploration__")
(defonce !cleanup (atom []))
(defonce !annotations (atom {}))  ;; id -> {:text :kind :comment :comment-el}
(defonce !next-id (atom 0))
(defonce !z-top (atom 1))

(defn qs
  [selector]
  (.querySelector js/document selector))

(defn qsa
  [selector]
  (array-seq (.querySelectorAll js/document selector)))

(defn px
  [n]
  (str (js/Math.round n) "px"))

(defn rect
  [el]
  (.getBoundingClientRect el))

(defn remember-cleanup!
  [f]
  (swap! !cleanup conj f)
  f)

(defn run-cleanup!
  []
  (doseq [f (reverse @!cleanup)]
    (try
      (f)
      (catch :default e
        (js/console.warn "overlay cleanup failed" e))))
  (reset! !cleanup [])
  (reset! !annotations {})
  (reset! !next-id 0)
  (reset! !z-top 1))

(defn ensure-overlay-root!
  []
  (or (.getElementById js/document overlay-root-id)
      (let [root (.createElement js/document "div")]
        (set! (.-id root) overlay-root-id)
        (set! (.. root -style -cssText)
              (str "position: fixed;"
                   "inset: 0;"
                   "pointer-events: none;"
                   "z-index: 2147483646;"))
        (.appendChild js/document.body root)
        (remember-cleanup! #(.remove root))
        root)))

(defn append-overlay!
  [node]
  (.appendChild (ensure-overlay-root!) node)
  node)

(defn highlight!
  ([el]
   (highlight! el {}))
  ([el {:keys [color fill padding]
        :or {color "#ff4d6d"
             fill "rgba(255, 77, 109, 0.10)"
             padding 6}}]
   (let [r (rect el)
         box (.createElement js/document "div")]
     (set! (.. box -style -cssText)
           (str "position: fixed;"
                "left:" (px (- (.-left r) padding)) ";"
                "top:" (px (- (.-top r) padding)) ";"
                "width:" (px (+ (.-width r) (* 2 padding))) ";"
                "height:" (px (+ (.-height r) (* 2 padding))) ";"
                "border: 2px solid " color ";"
                "background:" fill ";"
                "border-radius: 10px;"
                "box-sizing: border-box;"))
     (append-overlay! box)
     (remember-cleanup! #(.remove box))
     box)))

(defn make-draggable!
  "Make an element draggable. If the element contains a child with class
  `drag-handle`, only that child initiates drags. Uses mousedown/mousemove/
  mouseup rather than pointer events, and atoms for the listeners, so it
  runs the same in SCI-based REPLs such as Scittle and Epupp."
  [el]
  (let [!drag (atom nil)
        !on-move (atom nil)
        !on-up (atom nil)
        handle (or (.querySelector el ".drag-handle") el)]
    (reset! !on-move
      (fn [e]
        (when-let [{:keys [ox oy]} @!drag]
          (set! (.. el -style -left) (px (- (.-clientX e) ox)))
          (set! (.. el -style -top) (px (- (.-clientY e) oy))))))
    (reset! !on-up
      (fn [_]
        (reset! !drag nil)
        (set! (.. handle -style -cursor) "grab")
        (.removeEventListener js/document "mousemove" @!on-move)
        (.removeEventListener js/document "mouseup" @!on-up)))
    (let [on-down (fn [e]
                    (.preventDefault e)
                    (.stopPropagation e)
                    (set! (.. handle -style -cursor) "grabbing")
                    (let [r (.getBoundingClientRect el)]
                      (reset! !drag {:ox (- (.-clientX e) (.-left r))
                                     :oy (- (.-clientY e) (.-top r))}))
                    (.addEventListener js/document "mousemove" @!on-move)
                    (.addEventListener js/document "mouseup" @!on-up))]
      (.addEventListener handle "mousedown" on-down)
      (remember-cleanup! #(.removeEventListener handle "mousedown" on-down))
      el)))

(def tones
  {:note        ["#111827" "#f8fafc" "#cbd5e1"]
   :observed    ["#14532d" "#dcfce7" "#22c55e"]
   :hypothesis  ["#581c87" "#f3e8ff" "#a855f7"]
   :question    ["#78350f" "#fef3c7" "#f59e0b"]
   :alternative ["#0f172a" "#e0f2fe" "#0ea5e9"]
   :action      ["#7f1d1d" "#fee2e2" "#ef4444"]})

(defn annotate!
  "Create a rich annotation: highlight the target element and attach a bubble
  with a drag handle, close button, and a comment field for human input.
  Returns the annotation id (integer). The annotation is tracked in
  `!annotations` and can be read back with `read-annotations!`."
  ([selector text]
   (annotate! selector text {}))
  ([selector text {:keys [kind dx dy max-width]
                   :or {kind :note dx 16 dy 0 max-width 320}}]
   (when-let [target-el (if (string? selector) (qs selector) selector)]
     (let [ann-id (swap! !next-id inc)
           [fg bg border] (get tones kind (get tones :note))
           r (rect target-el)
           ;; Highlight box
           hi (.createElement js/document "div")
           _ (set! (.. hi -style -cssText)
                   (str "position:fixed;"
                        "left:" (px (- (.-left r) 6)) ";"
                        "top:" (px (- (.-top r) 6)) ";"
                        "width:" (px (+ (.-width r) 12)) ";"
                        "height:" (px (+ (.-height r) 12)) ";"
                        "border:2px solid " border ";"
                        "background:" (str (subs border 0 7) "18") ";"
                        "border-radius:10px;"
                        "box-sizing:border-box;"))
           _ (append-overlay! hi)
           ;; Bubble container
           node (.createElement js/document "div")
           _ (set! (.. node -style -cssText)
                   (str "position:fixed;"
                        "left:" (px (+ (.-right r) dx)) ";"
                        "top:" (px (+ (.-top r) dy)) ";"
                        "max-width:" (px max-width) ";"
                        "border:1px solid " border ";"
                        "border-radius:12px;"
                        "background:" bg ";"
                        "color:" fg ";"
                        "font:12px/1.4 -apple-system, BlinkMacSystemFont, sans-serif;"
                        "box-shadow:0 10px 30px rgba(0,0,0,0.20);"
                        "pointer-events:auto;"
                        "opacity:0.85;"
                        "display:flex; flex-direction:column; overflow:hidden;"))
           ;; Header bar (drag handle + close)
           header (.createElement js/document "div")
           _ (set! (.. header -style -cssText)
                   (str "display:flex; justify-content:space-between; align-items:center;"
                        "padding:4px 8px;"
                        "background:" border "33;"
                        "cursor:grab; user-select:none;"))
           _ (set! (.-className header) "drag-handle")
           label (.createElement js/document "span")
           _ (set! (.-textContent label) (str "#" ann-id " " (name kind)))
           _ (set! (.. label -style -cssText) "font-size:10px; font-weight:600; opacity:0.7;")
           close-btn (.createElement js/document "span")
           _ (set! (.-textContent close-btn) "\u00D7")
           _ (set! (.. close-btn -style -cssText)
                   (str "cursor:pointer; font-size:16px; font-weight:bold;"
                        "line-height:1; padding:0 4px; border-radius:4px;"
                        "color:" fg ";"))
           _ (.appendChild header label)
           _ (.appendChild header close-btn)
           _ (.appendChild node header)
           ;; Message body
           body (.createElement js/document "div")
           _ (set! (.. body -style -cssText) "padding:8px 10px;")
           _ (set! (.-textContent body) text)
           _ (.appendChild node body)
           ;; Comment area
           comment-row (.createElement js/document "div")
           _ (set! (.. comment-row -style -cssText)
                   "padding:4px 8px 8px; display:flex; gap:4px;")
           textarea (.createElement js/document "textarea")
           _ (set! (.. textarea -style -cssText)
                   (str "flex:1;"
                        "font:11px/1.3 -apple-system, sans-serif;"
                        "border:1px solid " border ";"
                        "border-radius:6px; padding:4px 6px;"
                        "resize:vertical; min-height:24px; max-height:120px;"
                        "background:white; color:#111;"))
           _ (set! (.-placeholder textarea) "Your comment...")
           _ (set! (.-rows textarea) 1)
           _ (.appendChild comment-row textarea)
           _ (.appendChild node comment-row)
           _ (append-overlay! node)
           ;; Track annotation
           _ (swap! !annotations assoc ann-id {:text text :kind kind :comment-el textarea})
           ;; Close removes both highlight and bubble
           close-fn (fn []
                      (.remove node) (.remove hi)
                      (swap! !annotations dissoc ann-id))
           _ (.addEventListener close-btn "click" close-fn)
           ;; Prevent textarea interaction from starting drags
           _ (.addEventListener textarea "mousedown" #(.stopPropagation %))
           ;; Sync comment text to atom on input
           _ (.addEventListener textarea "input"
               (fn [_] (swap! !annotations assoc-in [ann-id :comment] (.-value textarea))))
           ;; Register cleanup
           _ (remember-cleanup! #(do (.remove node) (.remove hi)
                                     (swap! !annotations dissoc ann-id)))]
       (make-draggable! node)
       ;; Click anywhere on annotation to bring to front
       (.addEventListener node "mousedown"
         (fn [_]
           (set! (.. node -style -zIndex) (str (swap! !z-top inc))))
         true)  ;; capture phase — fires before drag handle's stopPropagation
       ann-id))))

(defn read-annotations!
  "Return all live annotations, sorted by id, with any comments the human
  has entered. Lets the agent read the human's feedback back from the page."
  []
  (->> @!annotations
       (mapv (fn [[id {:keys [text kind comment-el]}]]
               {:id id
                :kind kind
                :text text
                :comment (when comment-el
                           (let [v (.-value comment-el)]
                             (when (pos? (count v)) v)))}))
       (sort-by :id)))
```

### Standalone helpers

The `highlight!` and `make-draggable!` functions remain useful on their own for quick probes. `annotate!` composes them into a full interactive annotation. Use whichever granularity fits the moment.

### Placement awareness

Annotations use `position: fixed` based on the target element's position at creation time. If the page scrolls after annotations are placed, they will be at the wrong coordinates — potentially off-screen. When annotating:

- Place annotations **after** scrolling to the area of interest
- If the page has been scrolled since annotations were created, reposition them into the viewport before asking the human to interact
- When annotating many items spread across the page, consider stacking annotations in a visible area (e.g. top-left) rather than anchoring each to its target
- Use `js/window.innerWidth` and `js/window.innerHeight` to verify annotations fall within the visible viewport

## Recipe: highlight one element

Use this when you need a fast focal point.

```clojure
(highlight! (qs "[data-test=save-button]"))
```

You can also pass a different color when you want a separate visual language for a different kind of note.

```clojure
(highlight! (qs ".sidebar")
            {:color "#0ea5e9"
             :fill "rgba(14, 165, 233, 0.10)"})
```

## Recipe: annotate an element

`annotate!` creates a numbered, draggable, closable annotation with a comment field. It returns an integer id.

```clojure
(annotate! ".primary-nav"
           "question: is this the area users read as page state or just navigation?"
           {:kind :question})
```

The human can drag it by the header bar, close it with ×, and type a comment in the text field at the bottom. The agent reads comments back with `read-annotations!`.

## Recipe: read back human comments

After the human has commented on annotations:

```clojure
(read-annotations!)
;; => ({:id 1 :kind :question :text "..." :comment "the human's reply"}
;;     {:id 2 :kind :observed :text "..." :comment nil})
```

This is how the page becomes a two-way communication surface.

## Recipe: compare two interpretations side by side

A useful move during co-exploration is to keep competing explanations visible at once.

```clojure
(let [el (qs ".status-banner")]
  (annotate! el "hypothesis: users read this as an error state"
             {:kind :hypothesis})
  (annotate! el "alternative: users read this as a passive warning"
             {:kind :alternative :dx 24 :dy 100}))
```

Now the human can react to the contrast directly, comment on each one separately, and close whichever interpretation they disagree with.

## Recipe: keep your cleanup deliberate

Treat cleanup as a first-class part of the workflow.

```clojure
(run-cleanup!)
```

A good habit is to call `run-cleanup!` before starting a fresh round of annotations so the page never accumulates stale exploration artifacts.

## Recipe: if you must mutate a real element, snapshot and restore

Overlay nodes are safer than mutating product DOM, but sometimes an inline style probe is the fastest way to learn something. When you do that, capture the old value and register cleanup immediately.

```clojure
(let [el (qs ".toolbar")
      previous-outline (.. el -style -outline)]
  (set! (.. el -style -outline) "3px solid #22c55e")
  (remember-cleanup! #(set! (.. el -style -outline) previous-outline)))
```

That keeps the experiment reversible.

## Recipe: open, close, and reopen transient UI intentionally

For modals, menus, and popovers, prefer the same interaction path a user would take.

```clojure
(defn click!
  [selector]
  (when-let [el (qs selector)]
    (.click el)
    el))

(click! "[data-test=open-settings]")
(annotate! "[role=dialog]"
           "question: which parts of this dialog are remembered when it reopens?"
           {:kind :question})

(click! "[role=dialog] [aria-label='Close']")
(click! "[data-test=open-settings]")
```

A few practical tips:

- attach bubbles outside the transient container if that container is recreated often
- use your overlays to mark what you want to compare before closing the UI
- do not confuse removing your own annotations with closing product UI

## Recipe: start a new exploration pass cleanly

A short rhythm that works well:

```clojure
(run-cleanup!)
(annotate! ".search-field" "observed: input value persists across route changes" {:kind :observed})
(annotate! ".results-panel" "question: should this empty state explain the filter?" {:kind :question})
```

Two or three annotations are often enough to move the conversation forward. If the screen gets crowded, synthesize, clean up, and start a fresh pass.
