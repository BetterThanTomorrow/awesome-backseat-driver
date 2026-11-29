---
name: automating-dev-workspaces
description: "How a dev workspace runs a product's development for a human and agents, and how to automate it: the dev repo beside the product repos, backing services, bb tasks, VS Code tasks, Joyride, Calva sessions and their start code, worktrees, and the agent contract. Use when: automating a dev workspace, adding a VS Code task or chain, starting or stopping services, moving backing services under running REPLs, writing a Joyride command for tasks or agents, restarting a test watcher or build watch from an agent, connecting Calva from a task, loading dev-only start code on connect, writing bb tasks that wait for databases or ports, deciding whether a step belongs in bb, a task, Joyride or the REPL, deciding what a window reload or a restart takes with it, writing a workspace's AGENTS.md, starting or restarting an extension's watch and Extension Development Host, writing a dev-environment library (start!, restart-watch!), restarting a window others work in, or when the running environment looks broken."
---

# Automating dev workspaces

A dev workspace runs a product's development on one machine, for a human and the agents working beside them. When work starts, everything is already running: the backing services, the REPLs, the test watchers, the build watches and the app. Where the human keeps many projects open, nothing starts when the window opens, and the human brings it all up with the default build task when they want it, or an agent does. The human drives it from the VS Code task list. Agents drive it from Joyride, the REPL and the shell. This skill is the map of that system, and the rules that keep it legible as it grows.

Other skills hold the details this one points to:

- The **joyride** skill, which comes with Joyride: the Joyride language, VS Code tasks from Joyride, and connecting Calva from a task.
- The **bbg** skill, in the babashka plugin: the worktree commands, `worktree`, `lock` and `claim`, which a project runs as `bb worktree` from a git dep in its `bb.edn`, or as `bbg worktree` through a bbg of the human's own. Its `references/worktrees.md` sets worktrees up in a project, `references/worktrees-vscode-part.md` has the VS Code part that starts and stops them, and `references/worktrees-agent-instructions.md` the checklist for agents working in a worktree.
- The **backseat-driver** skill, which comes with Backseat Driver: evaluating in the REPL sessions, and targeting a cljs runtime.
- The **shadow-cljs** skill, in the shadow-cljs plugin: a build's watch, its runtimes, an agent's page of its own, and evaluating outside `cljs.user`.
- The **repl-driven-extension-dev** skill, in this plugin: working in an extension's source window and its dev Extension Host. Starting and restarting them is [references/extension-development.md](references/extension-development.md) here.

## The dev repo and the product repos

The workspace file's first folder is the dev repo, named `<project>-dev` or `development`. It holds what belongs to the people developing rather than to the product:

| In the dev repo | What it is |
|---|---|
| `<project>-dev.code-workspace` | The folders, Calva's connect sequences and custom REPL commands, and settings |
| `.vscode/tasks.json` | The tasks, running in any folder through `${workspaceFolder:<name>}` |
| `.joyride/src/` | The VS Code part: Joyride namespaces the tasks and agents call |
| `bb.edn`, `scripts/` | The shell steps, with their tests |
| `dev/` | REPL code the product gets on its classpath in development, such as the start code |
| `worktrees.edn`, `worktrees/` | The worktrees, when the workspace has them |
| `AGENTS.md`, skills, `README.md` | The agent contract, and the human's list of tasks and docs |
| one file naming the machine in use | Which machine the backing services run on, when there are several |

The product repos are the other folders, and none of this goes into them. The product repo is shared with the team and with CI, so it changes at the team's pace. The dev repo is the developer's own, committed as it changes, and can follow the work day by day. When a product repo has dev tasks of its own, such as its E2E harness, the dev repo calls them rather than copying them.

## The tower

The workspace is six layers. Each stands on the one below it and reaches it through one kind of seam.

| | Layer | What it holds | Reached by |
|---|---|---|---|
| 1 | Backing services | Databases, brokers and the like, in a VM or containers; the tunnels and local host names that reach them | host and port |
| 2 | Shell | The dev repo's bb tasks, and the worktree commands, `worktree`, `lock` and `claim` | a command line |
| 3 | Tasks | The processes that keep running (REPL servers, watchers, tunnels) and the chains that start them in order | a task label |
| 4 | The VS Code part | Joyride namespaces doing what needs VS Code: tasks made per instance, pickers, progress, Calva connections, work that spans several processes | a command input, or Joyride's MCP server |
| 5 | The REPL | Calva's sessions, each connected to a running process, and the system the start code started there | a session key |
| 6 | The agent contract | AGENTS.md and the skills: what runs, the states the environment passes through, and who may start what | reading |

A worktree is a second copy of layers 3 to 5, with its own processes on its own ports and its own sessions, standing on the same backing services as the main checkout. That's why a worktree's system leaves the singletons alone, such as scheduled jobs and migrations, and why checkouts take turns on what they share.

When the product is a VS Code extension, the app is an editor window, the dev Extension Host: the Extension Development Host that runs the extension under development. The project it opens is a workspace of its own, with its tasks, sessions, start code and agents. The tower then comes twice, one inside the other. The outer one starts and restarts the inner one, and the inner one starts its own REPLs and reports when they're up. [references/extension-development.md](references/extension-development.md) covers it.

### Where each thing lives

Each piece runs in some process: a task under VS Code's terminal host, a REPL session, a Joyride atom or an agent running as an extension in a window's extension host, a jack-in as a child of that extension host. A restart ends one process and takes with it what lives there. What lives elsewhere stays. A child that the dying process doesn't take down is left orphaned, and it piles up with each restart. Know where each piece lives before building a restart or calling one. A server in a window that reloads often runs as a task that Calva connects to, so it stays.

### Operations move through the layers

- **A cold start builds bottom up.** Boot the machine, open the tunnels, wait until the services answer, start the REPL servers and watchers, connect Calva, and start the system in the REPL.
- **A stop tears down top down.** Disconnect Calva, end the processes, close the tunnels, stop the machine.
- **A change to a lower layer under running upper layers pauses what depends on it.** Moving the databases to another machine halts the system in every session that runs one, moves the tunnel, waits for the databases, and starts the systems again. The REPL processes keep running through it, so what was defined in them survives.
- **A restart touches one process.** End it, wait until it's gone and its port is free, start it, and wait until it's ready.

Before building a new operation, write down which layers it touches and in what order. A start that isn't bottom up, or a stop that isn't top down, leaves some step waiting on something that isn't there.

## The rules that hold it together

1. **Each step goes on the lowest layer that can do it.** A step that needs a shell and nothing more is a bb task, even when a task or Joyride calls it. Joyride does what needs VS Code, and the REPL does what lives inside the process. Lower layers can be tested, run without the editor, and called by every layer above.
2. **Each fact has one home.** Which machine is in use is one file. Ports and worktree names come from the worktree commands. Which sessions exist comes from Calva's API. Everything else asks that home rather than keeping a copy, so no rule is kept in two languages.
3. **Readiness is observed, at the level the next step needs.** Wait for the thing itself: a query the system's start will make, an nREPL port that answers, a build that reports ready. A TCP connect through a tunnel's local end succeeds whether or not the service behind it answers, and a fixed sleep fails on the day the service takes longer to start. A signal an earlier run left behind doesn't count: compare a file's time with when this run started, or with the file the step before it wrote. A build that compares contents, such as tsc with `incremental`, writes nothing when nothing changed, so its files' times can't say it is done, and a wait on them gets a budget and a result that says it wasn't confirmed.
4. **Names are addresses.** Task labels read `area: action`, like `services: start` and `worktree: stop`. A task made per instance carries the instance's name in its label. Session keys are `<checkout>-clj` and `<checkout>-cljs`. Code and agents find things by these names, so names are derived by a rule rather than typed by hand.
5. **Every control has a handle for the human and one for agents, and its result is data.** The human runs a task. An agent calls the Joyride function behind it. The result is a map of what each step found or did, kept by the operation's name, so an agent that awaits the call and one that reads later after the human's run see the same thing. A long operation returns at once and keeps its status as it goes, and an agent polls it. A short one resolves to the map when it's done. A message shown to the human is never awaited by the steps an agent waits on.
6. **Starts leave running things alone, and restarts and stops wait for the end.** A start of something that runs reports that it runs. Whether it runs is asked of the process, by its port file and an open port, with the task list as a second check: right after a window reload the task list doesn't yet show tasks that still run, and after a terminate it still shows a task that is ending. A restart ends the process, waits until its port is free, then starts it. A stop disconnects the clients before it ends the servers.
7. **Failures show up where a human can read them.** A step that can fail, such as a prepare or a provisioning run, runs as a visible task, and the error message names its terminal.
8. **Who may do what is written down.** The agent contract lists what agents start and restart themselves, such as a stuck test watcher or a worktree they need, and what is the human's, such as the REPL servers, the backing services, and page reloads in the human's browser. An agent never restarts the window it runs in, since its own call dies with it. Before restarting a window, the agent finds out who works there, as [references/extension-development.md](references/extension-development.md) describes for a dev Extension Host.
9. **Quiet by default.** JVMs run headless, browsers for checks are headless, and one-shot tasks close their terminal silently. Nothing takes focus from where the human is typing.
10. **What the checkouts share, they take turns on.** A command that can serve one checkout at a time runs through `lock`. A check that writes shared data and restores it takes a `claim` first.

## Adding a piece of automation

1. **Name the outcome, and who triggers it:** the human, an agent, or both.
2. **List its steps, and place each one on its layer** with rule 1. Write down the order of the layers it touches.
3. **Shell steps** become bb tasks in the dev repo, thin task bodies calling a namespace in `scripts/`, with a `test:<script>` task when the script has logic. A step every project could use goes in a bbg of the human's own instead (the **bbg** skill).
4. **Processes and chains** become tasks. Long-running processes are background tasks with a readiness matcher. The human's entry point is a compound task that depends on the chain.
5. **VS Code steps** go in a Joyride namespace in `.joyride/src`, reached from the task list through a command input, with a function an agent can call and a status it can poll.
6. **REPL steps** go in the start code in the dev repo's `dev/`, or in a custom REPL command when the human runs them by hand.
7. **The agent contract** gets the new states, their signals, and who may run the new operation. [references/agent-contract.md](references/agent-contract.md) is the checklist.
8. **The dev repo's README** lists the new task for the human.

Build the Joyride part in the Joyride REPL, piece by piece, trying each as you go. Run the bb tests. Then try the whole operation from both handles, the task and the agent function, from each state it can meet: cold, partly running, all running, and right after a window reload. Check that it leaves running things alone, and count the processes and windows afterwards. Commit in the dev repo.

[references/patterns.md](references/patterns.md) has the working code for each layer, and the traps found so far.

## Reading a running workspace

When something looks broken, find out which state the workspace is in before calling it a bug. The human changes the environment without telling agents: they restart a REPL, move the databases, reload the app's tab, or stop a worktree. The agent contract names these states and their signals. The first checks are usually these:

- Which tasks run: `vscode/tasks.taskExecutions` from Joyride.
- Which REPL sessions are connected: Backseat Driver's session list, or Calva's `listSessions`.
- Whether the system in a session is whole, by comparing the keys of its config with the keys of the running system.
- Which machine the services are on, from the dev repo's machine file.
- Whether a port answers, and whether a query through it answers.
- Which window you run in, and who else works in the windows an operation reaches. `bb list` in the window registry, `~/.config/vscode-mcp/registry`, run from a window's terminal, lists that window first, and the harness's session list shows the other agents.

A check that overlapped a state change runs again once the environment has settled, and the report says that it overlapped.

## When the workspace teaches something

A lesson from one workspace lands where it holds. What holds only for one product, such as its task labels, its machines, its ports and its data, goes into that workspace's AGENTS.md or skills, in the same session, and is committed in the dev repo. What holds in any dev workspace, such as a trap in VS Code's task API or a readiness check that works, is for this skill: tell the human what you found, and why, in a few lines. They can open an issue on [awesome-backseat-driver](https://github.com/BetterThanTomorrow/awesome-backseat-driver/issues), where the skill is maintained. The installed skill is a copy that the plugin's next update replaces, so the fix belongs there, not in this file. A lesson that splits lands in both places.
