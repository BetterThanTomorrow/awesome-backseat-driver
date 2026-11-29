# babashka

Babashka scripting, bb.edn tasks, and bbg: global Babashka tasks you run from any folder, with commands for running a project's branches side by side in worktrees.

Version: 0.1.5

## Install in Claude Code

```
/plugin install babashka --marketplace BetterThanTomorrow/awesome-backseat-driver
```

## Skills

### babashka

Write idiomatic Babashka (bb) scripts and modules. Covers babashka.fs, babashka.process, babashka.cli, babashka.http-client, and built-in namespaces. Use when: writing bb scripts, creating or modifying a task, REPL-driven Babashka development, editing .clj files in directories with bb.edn or scripts/ folders, using Backseat Driver tools with Babashka.

### babashka-tasks

Write idiomatic bb.edn tasks: thin wrappers delegating to scripts/*.clj modules. Use when: creating or modifying a bb task, babashka tasks, editing bb.edn or {scripts,bb}/*.clj files, using Backseat Driver tools with Babashka.

### bbg

Global Babashka tasks with bbg: a bbg command that runs the human's own bb.edn tasks from any folder, how to set one up from scratch and keep it up, a Babashka REPL that Calva finds, and the worktree commands that run git branches side by side. Use when: setting up global bb tasks or tasks available from any directory, adding a task to bbg, bbg tests or tab completion, starting a Babashka nREPL with a port file (bb-nrepl), setting up worktrees in a project, running branches in parallel, ports colliding between checkouts, adding worktrees, writing worktrees.edn, building a project's VS Code part to start and stop worktrees, making a project's tasks take their ports from a worktree, letting checkouts take turns on E2E tests or shared data, writing a project's instructions for agents working in worktrees, or bringing a project's worktree setup up to date.
