# repl-ui

Live UI work through the REPL: mocks of proposed screens that the running app draws with its own data, and notes drawn on the live UI to explore it together with the human, whatever library renders it.

Version: 0.1.0

## Install in Claude Code

```
/plugin install repl-ui --marketplace BetterThanTomorrow/awesome-backseat-driver
```

## Skills

### repl-ui-mocks

Builds a live mock of proposed UI: view code written in the REPL that the running app draws, fed by the data the app has loaded, and saved as a dev namespace the human can bring up again, screenshot and share. By default the mock is wired into the app by redefining the real view (and props) functions; a separate render root is the alternative. A finished mock can be packaged as a page that opens from disk, zipped and sent to people who cannot run the app. Use when: someone asks what a screen, modal, tab, panel or redesign would look like, asks to mock, sketch, prototype or preview UI, or wants something to screenshot or send to others, in a Clojure, ClojureScript, Scittle, Squint or Joyride project with a connected REPL, whether it renders with Replicant, Reagent, re-frame or something else. Preferred over static mocks (canvas, images, hardcoded HTML) unless the human asks for those.

### repl-ui-coexploration

Collaborative REPL-driven exploration of a running browser UI by adding temporary overlays, callouts, highlights, annotations, and explanatory bubbles to the live screen, with comment fields the human types into and the agent reads back. Use when: annotate live UI, inspect a running app, highlight elements, explain a screen, point at something on the page, co-explore unclear feedback, investigate vague bugs or UX friction, build shared understanding, or test hypotheses in browser ClojureScript or a Scittle page via the REPL.
