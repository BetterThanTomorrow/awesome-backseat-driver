---
name: bbg
description: "Global Babashka tasks with bbg: a bbg command that runs the human's own bb.edn tasks from any folder, how to set one up from scratch and keep it up, a Babashka REPL that Calva finds, and the worktree commands that run git branches side by side. Use when: setting up global bb tasks or tasks available from any directory, adding a task to bbg, bbg tests or tab completion, starting a Babashka nREPL with a port file (bb-nrepl), setting up worktrees in a project, running branches in parallel, ports colliding between checkouts, adding worktrees, writing worktrees.edn, building a project's VS Code part to start and stop worktrees, making a project's tasks take their ports from a worktree, letting checkouts take turns on E2E tests or shared data, writing a project's instructions for agents working in worktrees, or bringing a project's worktree setup up to date."
---

# bbg

bbg is the human's own set of Babashka tasks, run from any folder: `bbg <task>` anywhere, the way `bb <task>` runs a project's tasks. Each human builds their own from a small recipe. [my-bbg](https://github.com/PEZ/my-bbg) is one such bbg, and the recipe comes from borkdude's answer on [ClojureVerse](https://clojureverse.org/t/help-utilizing-babashka-tasks-globally/8026/2).

A bbg is a project's bb tasks with a wrapper in front. The **babashka-tasks** skill's patterns hold for every task here, and the **babashka** skill's for every module. This skill holds what is particular to a global set: the wrapper, where the parts live, and how the set is kept up.

## The shape of the recipe

```text
~/.config/bbg/
├── bbg              # the wrapper, linked from a folder on the PATH
├── bb.edn           # thin tasks
├── scripts/         # the tasks' modules
├── test/            # the modules' tests
└── completions.zsh  # tab completion for tasks and their options
```

- **The wrapper** runs `exec bb --config ~/.config/bbg/bb.edn "$@"`. bb reads bbg's `bb.edn` and resolves its `:paths` against bbg's folder, while the task runs in the folder bbg was called from. A project's own `bb.edn` there is ignored. A task works on the caller's folder through relative paths, or `(System/getProperty "user.dir")`. A module that needs bbg's own folder finds it from `(System/getProperty "babashka.config")`, the path of bbg's `bb.edn`.
- **Thin tasks** in `bb.edn`, each with a `:doc`, call a function in a module.
- **Modules** in `scripts/`, one for each task, with a `cli-spec` when the task takes options.
- **A link on the PATH**, such as `~/bin/bbg`, points at the wrapper.

`bbg tasks` lists the tasks. A task whose name starts with `-` is left out of the list, and still runs.

## Keeping it up

### Adding a task

A task is added as babashka-tasks' workflow says, working in bbg's folder:

1. Develop the module's functions in bbg's REPL, the pure ones first.
2. Write the module in `scripts/`, and its test namespace in `test/`. Add the test namespace to `-bbg:test`'s `:requires`.
3. Add the thin task to `bb.edn`, with a `:doc` that says what it does and lists its options, and the module to the top-level `:requires`.
4. When the task takes options, add its `cli-spec` to `-bbg:task-options`, so tab completion offers them.
5. Run `bb -bbg:test` in bbg's folder, and the task as `bbg <task>` from another folder.
6. Commit.

### The test and watch tasks

`-bbg:test` runs the tests, and `-bbg:watch` runs them again whenever a file in `scripts/` or `test/` changes. Both run in bbg's folder, as `bb -bbg:test` and `bb -bbg:watch`.

### REPL work on bbg

Open bbg's folder in the editor and give it a Babashka REPL: Calva's jack-in with the Babashka project type, or `bbg bb-nrepl` in a terminal in bbg's folder, followed by Calva's connect. Either way the REPL has bbg's `:paths`, so modules and tests load with `require`. The babashka skill's REPL gate and REPL safety hold here too.

### A git repo of its own

bbg's folder is a git repo, so each task's history stays with its test, and another machine gets the same bbg with a clone and the link. Pushing it to a remote is the human's choice.

## Two parts other projects use

- **`bb-nrepl`** starts a Babashka nREPL server and writes its port to `bb/.nrepl-port`, where Calva looks for a Babashka REPL's port. It is a module to copy, into a bbg or a project.
- **The worktree commands**, `worktree`, `lock` and `claim`, run a project's branches side by side, each worktree with its own ports, processes and REPLs, and let the checkouts take turns on what they share. They are a library in my-bbg's `lib/worktrees`. A project depends on it by git in its own `bb.edn`, or a bbg of the human's own has it as one of its deps.

my-bbg's README lists its other tasks, such as one that switches between Babashka versions, for ideas.

## When something here doesn't fit

When the agent had to work something out that this skill should have told it, or a command didn't fit the project, it writes down what and why in a few lines, for the human to open as an issue: on [awesome-backseat-driver](https://github.com/BetterThanTomorrow/awesome-backseat-driver/issues) when it is about this skill, or on [my-bbg](https://github.com/PEZ/my-bbg/issues) when it is about the worktree commands or `bb-nrepl`.

## References

- [references/setting-up-from-scratch.md](references/setting-up-from-scratch.md): read when the human has no bbg yet, or rebuilds one. The steps in order, from the folder to the git repo.
- [references/bb-nrepl.md](references/bb-nrepl.md): read when a Babashka REPL started outside Calva needs a port file Calva finds, or when adding `bb-nrepl` to a bbg or a project.
- [references/worktrees.md](references/worktrees.md): read when a project needs branches running side by side, its ports collide between checkouts, or its worktree setup is to be brought up to date.
- [references/worktrees-vscode-part.md](references/worktrees-vscode-part.md): read in full before building the project's VS Code part, which starts and stops worktrees and connects Calva. It stands on the **joyride** skill, which comes with Joyride, and the **backseat-driver** skill, which comes with Backseat Driver.
- [references/worktrees-agent-instructions.md](references/worktrees-agent-instructions.md): read when writing the project's instructions for agents working in a worktree.
