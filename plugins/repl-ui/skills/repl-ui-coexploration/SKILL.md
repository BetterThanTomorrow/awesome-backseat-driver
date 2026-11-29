---
name: repl-ui-coexploration
description: 'Collaborative REPL-driven exploration of a running browser UI by adding temporary overlays, callouts, highlights, annotations, and explanatory bubbles to the live screen, with comment fields the human types into and the agent reads back. Use when: annotate live UI, inspect a running app, highlight elements, explain a screen, point at something on the page, co-explore unclear feedback, investigate vague bugs or UX friction, build shared understanding, or test hypotheses in browser ClojureScript or a Scittle page via the REPL.'
---

# REPL UI Co-exploration

Turn the running UI into a temporary shared whiteboard.

This skill helps the human and the agent explore an unclear problem together by inspecting a live browser UI through the REPL and adding reversible annotations directly on the page. The goal is not to present a finished answer too early. The goal is to make the current understanding visible so both of you can point at the same thing, disagree productively, and refine the picture together.

Browser ClojureScript comes first here. The skill is written for any setup where you can evaluate ClojureScript against a running page and access the DOM, whatever library renders the page.

It stands on the **clojure** skill, in the clojure plugin, for REPL-first work, and on the **backseat-driver** skill, which comes with Backseat Driver, for evaluating in the page, but the moves work with any browser REPL. **repl-ui-mocks**, in this plugin, shows UI that does not exist yet. This skill annotates the UI that exists today.

## When to use this skill

Use this skill when the situation is still fuzzy and a live shared surface will help:

- vague bug reports
- user feedback that says something feels off
- feature ideas that are still looking for the right interaction
- unclear UX friction
- disagreement or mismatch in understanding between the human and the agent
- situations where explaining the current screen is easier if you can point to it directly
- moments when a temporary overlay is more useful than another paragraph in chat

## Prerequisites

- A running browser-based ClojureScript app, or a page with a Scittle REPL
- A REPL workflow with DOM access to the live page
- Enough grounding in the code and context to avoid decorating the wrong problem
- A cleanup path for any temporary nodes, listeners, or styles you add

Any browser CLJS REPL setup can work here as long as you can inspect live state, inspect the DOM, and evaluate code against the running page.

The overlay lives in the page the REPL evaluates in, which should be the tab the human is looking at. With shadow-cljs, every tab is a runtime of its own, and a reload replaces it: the **shadow-cljs** skill, in the shadow-cljs plugin, has that, and the **backseat-driver** skill has how to evaluate on a given tab's runtime. A reload takes the overlay away, with the comments the human typed into it, so read the comments back before anything reloads the page.

## Collaboration principles

### Ground first, annotate second

Read relevant code, docs, notes, issue text, or feedback before changing the screen. The overlay layer should sharpen understanding, not replace basic orientation.

### Make hypotheses visible

Use annotations to show what you think is happening, what is confirmed, what is only a guess, and what needs a reaction from the human.

### Keep the surface obviously temporary

These augmentations are exploration tools. They should be easy to add, easy to move, easy to revise, and easy to remove.

### Optimize for shared understanding

A good annotation invites response. Numbered callouts, short labels, and explicit question markers often work better than long monologues.

### Prefer reversible moves

Small, temporary probes beat wide, sticky UI changes. Add the minimum needed to see and discuss the current hypothesis.

### Make overlap survivable

When bubbles or notes may overlap, make them draggable so the human and the agent can rearrange them during the session instead of fighting z-index and placement.

## Workflow

1. **Ground the problem**
   Read code and context first. Name what is known, what is unclear, and what the exploration should help reveal.

2. **Inspect the running app**
   Use the REPL to check live state, DOM structure, geometry, computed styles, event targets, and current values.

3. **Create a temporary overlay layer**
   Add a dedicated root for annotations so the exploration stays separate from product UI and is easy to clean up.

4. **Mark the screen**
   Highlight elements, attach short bubbles, bracket regions, label state sources, or mark flows between controls and results.

5. **Co-explore with the human**
   Ask for reactions to specific callouts, move notes when they overlap, rewrite labels together, and compare interpretations on the live screen.

6. **Synthesize**
   Convert the surviving annotations into a clearer problem statement, a shortlist of likely causes, or the next implementation step.

7. **Clean up**
   Remove overlay nodes, listeners, and temporary styles. Leave the running app in a clean baseline state.

## Cleanup discipline

Cleanup is part of the skill, not an optional afterthought.

- Keep temporary UI in a dedicated overlay root when possible
- Track cleanup actions while you explore
- Restore mutated inline styles if you changed real product elements
- Remove event listeners used for dragging or inspection
- Intentionally close or reopen transient UI when that is part of the exploration
- End with a clean page that does not carry exploration debris into the next task

## Practical annotation moves

A few dependable moves show up again and again:

- outline one element to focus attention
- shade a region to say this area belongs together
- attach a short bubble that says `observed`, `hypothesis`, `question`, `alternative`, or `action`
- number callouts so the conversation can reference them quickly
- let the human close annotations they've addressed or disagree with
- let the human comment on annotations to give feedback right on the page
- read back comments with `read-annotations!` to see what the human thinks
- compare two interpretations side by side on the same screen
- reopen a modal or panel intentionally to check whether the same explanation still holds
- make bubbles draggable when the page is dense or several notes point at the same area
- click an annotation to bring it to the front when multiple annotations overlap
- annotations are translucent so the underlying UI stays visible through them

## References

- [Workflow guide](references/workflow.md) — a detailed path from fuzzy problem to shared understanding
- [Overlay recipes](references/overlay-recipes.md) — reusable patterns for highlights, bubbles, draggable annotations, modal probing, and cleanup

## When this skill falls short

When the work shows that this skill is wrong, or leaves out something it should have said, tell the human what you found. They can open an issue on [awesome-backseat-driver](https://github.com/BetterThanTomorrow/awesome-backseat-driver), where the skill is maintained. The installed skill is a copy that the plugin's next update replaces, so the fix belongs there, not in this file.
