# uniflow

The Uniflow action and effect loop for ClojureScript, Squint and SCI programs, in a browser app with a view or in a program without one, such as a VS Code extension.

Version: 0.1.0

## Install in Claude Code

```
/plugin install uniflow --marketplace BetterThanTomorrow/awesome-backseat-driver
```

## Skills

### uniflow

The Uniflow action and effect loop for ClojureScript, Squint and SCI programs: pure actions decide, effects do the side effects, and the loop is the only reader and writer of the state. Use when: building or refactoring a unidirectional action/effect loop, adding actions or effects, dispatching from a view, a command, a listener or a request, awaiting effects and threading :uf/prev-result, gather-then-decide async workflows, enriching actions with the time or event data, testing actions with plain data, auditing swap!, reset! or state reads outside the loop, or planning state and event architecture. For a browser app with a view, such as one rendered with Replicant, and for a program without a view, such as a VS Code extension or a browser extension's background worker.
