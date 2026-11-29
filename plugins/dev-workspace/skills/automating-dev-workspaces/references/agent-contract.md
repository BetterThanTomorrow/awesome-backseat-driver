# The agent contract

What a dev workspace's AGENTS.md tells agents about the running environment, as a checklist. Each item says what the text should cover. The workspace's own text uses its own task labels, session keys, machines and commands. Details that only some work needs go in a skill or a doc the AGENTS.md points to, with the signal that should make an agent load it, so daily work doesn't carry them.

## What runs

- **The engines are started.** List what runs when work starts, by task label: the backing services, the REPL servers, the test watchers, the build watches, the app. Say that an agent that thinks one of them isn't running tells the human rather than starting it, except for those listed under "Who restarts what".
- **The sessions.** Name each REPL session key and the process behind it. Say how to list what is connected.
- **How agents reach each layer.** Name the tools: Joyride's MCP server for the VS Code part, with the `who` the agent passes; Backseat Driver for the REPL sessions and their output log; bb tasks in the dev repo for the shell steps. Say which questions belong in the REPL rather than in a shell script. The MCP servers are configured at the user level, without a port file, so the workspace keeps no `.mcp.json` that goes stale. Name `bb mcp` as the way in when they didn't connect.
- **The feedback loops.** Say where test results and compile errors show up, and what an agent does when it can't read them: the one-shot command that runs the full suite, with every option it needs to run quietly.

## Who restarts what

A table of what agents start and restart themselves, and what is the human's. A good default:

| Agents do it | The human does it |
|---|---|
| Restart a stuck test watcher, through Joyride | Start or restart a REPL server or a JVM |
| Restart a build's watch when the cljs REPL is stale | Start, stop or move the backing services |
| Start a worktree they need, and stop one they started for a short check | Stop a worktree someone else may be working in |
| Open and end a headless page of their own | Reload, log in or navigate in the human's browser |
| Commit in the dev repo | Push |

The agents' column covers what is cheap, comes back by itself, and touches nothing of the human's. A library that restarts a whole chain and returns what it did can move an item over. In an extension's dev workspace, the `dev-environment` library brings the watch, Calva's connections and the dev Extension Host back in seconds, so agents start the dev environment and restart the watch and the dev Extension Host themselves, and say in the chat what they did ([extension-development.md](extension-development.md)). Two lines go with that: an agent never restarts the window it runs in, so an agent in the dev Extension Host asks the source window's agent; and an agent finds out who works in the dev Extension Host before restarting it. For each item in it, give the code or the command, and the signals that call for it. For a stuck test watcher, those are typically a reload error with every test skipped, a compiler exception after a checkout, a summary that repeats unchanged, or no reaction to saves. Say how an agent knows the restart worked, such as a full test summary rather than another reload error.

## The states of the environment

The human changes the environment without telling agents. List each state the workspace passes through that can look like a bug, with how it shows, what is gone or stale, and what an agent does. The usual ones:

- **Running.** How to check that it is whole, such as comparing the system's keys with the config's.
- **The backing services moving.** The operation that moves them, what it halts, how long it takes, and that an agent waits for the systems to come back rather than starting them. What was defined in the REPL survives. Connections and clients taken from the old system are stale, and the data may differ, since it comes from another machine.
- **A move that stopped halfway.** How it shows, such as some systems still halted and an error message naming them, and that an agent tells the human.
- **A restarted process.** What is gone: helpers, scratch namespaces, inline defs, mocks. An agent defines them again.
- **A library reloaded under a held config.** How it shows, and the form that reads the config again without touching the running system.
- **A process out of memory.** How it shows, how to confirm it, and that the restart is the human's.
- **A stale browser runtime.** How it shows, the form that confirms it, the fix an agent runs, and the reload it asks the human for.
- **A reloaded window.** For the window that reloaded: the tasks run on, while the REPL sessions, Joyride's state and the agents' work in progress are gone, and the task list is empty for a moment. Say what brings the sessions back, by itself or by the start task, and how an agent knows it's done, such as the start's report.
- **A restarted dev Extension Host**, for an extension workspace, seen from both windows: what the source window's map says, when the test project's sessions are back, and where its report is read.

Say that a check which overlapped one of these runs again once the environment has settled, and that the report says it overlapped.

## The shared app

- **The human's tab is shared.** The browser tab the REPL reaches is the one the human uses. While an agent works, the human may load other data, reload the page, or click around, and none of that shows in the REPL's output log. An agent finds out what changed before calling it a bug, defines helpers and mocks again after a reload, and tells the human when what they do gets in the way of a check.
- **A page of the agent's own.** Most checks fit better in a headless page of the agent's own. Say how to open it, how to target its runtime, and that the agent ends it when done, since the human's evaluations land in it while no tab of theirs is open.
- **Shared data.** What every checkout reads and writes, which actions write it, and that an agent asks before those. An agent may change the tab's state for a check, but saves nothing to shared data without asking.

## Taking turns

Name the commands that run through `lock` and the checks that take a `claim`, and why each one needs it. Say to run locked commands in the background. The **bbg** skill's `references/worktrees-agent-instructions.md`, in the babashka plugin, has the full checklist for worktrees.

## Quiet

Say that every JVM an agent starts from the shell runs headless, that browser checks and E2E runs are headless unless the human asks otherwise, and why: a window that takes focus interrupts the human's typing.

## Where the rest lives

Point to the docs for rare work, such as provisioning a machine or a failure only a fresh machine shows, with the signals that should make an agent read them. Point to the dev repo's README for the human's view of the tasks. Say that a lesson about the workspace changes the contract or the skill in the same session, and is committed.
