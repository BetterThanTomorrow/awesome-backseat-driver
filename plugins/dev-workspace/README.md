# dev-workspace

A dev workspace where one task starts everything for the human and the agents beside them, and REPL-driven work on a VS Code extension across its source window and Extension Development Host.

Version: 0.1.0

## Install in Claude Code

```
/plugin install dev-workspace --marketplace BetterThanTomorrow/awesome-backseat-driver
```

## Skills

### automating-dev-workspaces

How a dev workspace runs a product's development for a human and agents, and how to automate it: the dev repo beside the product repos, backing services, bb tasks, VS Code tasks, Joyride, Calva sessions and their start code, worktrees, and the agent contract. Use when: automating a dev workspace, adding a VS Code task or chain, starting or stopping services, moving backing services under running REPLs, writing a Joyride command for tasks or agents, restarting a test watcher or build watch from an agent, connecting Calva from a task, loading dev-only start code on connect, writing bb tasks that wait for databases or ports, deciding whether a step belongs in bb, a task, Joyride or the REPL, deciding what a window reload or a restart takes with it, writing a workspace's AGENTS.md, starting or restarting an extension's watch and Extension Development Host, writing a dev-environment library (start!, restart-watch!), restarting a window others work in, or when the running environment looks broken.

### repl-driven-extension-dev

REPL-driven VS Code extension development through two windows: the source window on the extension repo, and the dev Extension Host, VS Code's Extension Development Host, running the extension under test, whose extension host is a live REPL runtime. The human, the agent and the REPL work as a team: the human evaluates from fiddle files, and the agent creates and tends them. Covers first footing in the running extension, what hot reload reaches and what needs a reload or a restart, compiling through the watch, reaching the test project through Calva's API, and the webview screenshots to ask the human for. Use when: evaluating in the running extension, reaching the test project from the outer REPL, deciding whether a change needs a reload, a restart or only a REPL check, checking that activation works, restarting the watch or the dev Extension Host, building while the watch runs, getting extension webview screenshots for a design review, creating or tending a fiddle, or working in a Rich Comment Form.
