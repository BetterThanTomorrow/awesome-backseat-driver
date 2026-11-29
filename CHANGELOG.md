# Changelog

Changes to Awesome Backseat Driver

## [Unreleased]

## [1.0.20] - 2026-11-29

- Add the bbg skill to the babashka plugin: global Babashka tasks set up from scratch, `bb-nrepl`, and worktree commands for running branches side by side. babashka-tasks hands setting up global tasks over to it
- Add the shadow-cljs plugin: working with a build through its watch
- Add the uniflow plugin: the Uniflow action and effect loop, for a browser app with Replicant and for a program without a view, such as a VS Code extension
- Add the replicant plugin: building views with Replicant through an agent and the REPL
- Add the repl-ui plugin: live mocks of a proposed screen, and notes drawn on a running UI
- Add the dev-workspace plugin: automating a dev workspace, and REPL-driven work on a VS Code extension
- Let the clojure skill teach how each runtime awaits a promise, including ClojureScript's own `await`
- Let babashka-tasks' tab completion read the options of a `cli-spec` written either way, with `:coerce` or with `:spec`

## [1.0.19] - 2026-11-27

- Add Claude Code plugin manifests, with Claude Code versions of the clojure-editor and non-clojure-editor agents

## [1.0.18] - 2026-09-25

- REPL verify -> epupp skill fixes

## [1.0.17] - 2026-09-25

- Update the Epupp skill to match current functionality

## [1.0.16] - 2026-09-23

- Add more progressively disclosed use cases for Clojure skill.

## [1.0.15] - 2026-06-06

- Add Cursor plugin manifests
- Add flat Clojure edit delegation with subagent-only structural and non-Clojure editor workers.

## [1.0.14] - 2026-05-17

- Update clojure-editor agent to match Backseat Driver v0.0.34 editing tool

## [1.0.13] - 2026-05-06

- Remove joyride plugin (because not needed, Joyride provides it)

## [1.0.12] - 2026-05-06

- Update descriptions for agent and skill discovery and dispatch

## [1.0.11] - 2026-05-05

- Add plugin READMEs

## [1.0.9] - 2026-05-05

- Bump updated plugin versions

## [1.0.7] - 2026-05-05

- Add Squint Clojure dialect skill

## [1.0.5] - 2026-05-05

- Add Clojure dialects section to `clojure` skill, plus first stab at dialect references

## [1.0.3] - 2026-04-30

- Add joyride plugin (routing skill to load Joyride extension's bundled skills)

## [1.0.1] - 2026-04-30

- Remove joyride plugin (which is now bundled with Joyride itself)

## [1.0.0] - 2025-03-30

- First release