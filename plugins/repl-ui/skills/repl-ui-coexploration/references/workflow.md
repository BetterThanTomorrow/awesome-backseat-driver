# Workflow: from vague problem to shared understanding

This workflow is for moments when the problem is still blurry.

Maybe the starting point is a short bug report. Maybe a human says the screen feels wrong but cannot yet say why. Maybe there is a feature idea and several possible interpretations. Maybe the agent and the human are talking past each other. In all of those cases, the live UI can become a shared thinking surface.

The sequence below is intentionally simple:

1. start from the blur
2. ground in code and context
3. inspect the running app
4. annotate the live UI
5. react together
6. probe transient UI intentionally when needed
7. synthesize
8. clean up

## 1. Start from the blur

Begin by capturing the problem in plain language before trying to solve it.

Useful prompts:

- What is the raw feedback in the user's own words?
- What do we already know from code or prior investigation?
- What is still ambiguous?
- What would be useful to point at on the live screen?

A helpful first split is:

- **observed** — something already confirmed
- **hypothesis** — a possible explanation
- **question** — something to verify with the human or the REPL
- **alternative** — another interpretation worth comparing

That split tends to keep the exploration honest.

## 2. Ground in code and context before augmenting the screen

Read before decorating.

Typical grounding work:

- read the relevant namespace or component entrypoint
- read nearby docs, issue text, or design notes
- locate the state or data flow that feeds the screen. In a Uniflow app, that is the state and the actions the view dispatches, as the **uniflow** skill, in the uniflow plugin, describes. With Replicant, the view functions draw the screen from that state, as the **replicant** skill, in the replicant plugin, describes
- identify likely DOM targets or interaction hotspots
- note vocabulary already used by the codebase or the human

The goal is not to understand everything. The goal is to avoid putting persuasive-looking annotations on top of a misunderstanding.

## 3. Inspect the running app through the REPL

Once you are oriented enough, inspect the live page.

Common checks:

- which element actually owns the behavior you care about
- what its bounding box and computed styles are
- what state or props currently drive the visible text or layout
- whether a modal, menu, tooltip, or panel is created, reused, or torn down
- whether the thing the human is pointing at is the real source of the behavior or just a symptom

Try to separate facts from interpretation as you inspect. The overlay layer gets more useful when the labels are explicit about that difference.

## 4. Create a temporary annotation layer

Create one dedicated overlay root for exploration. This pays off quickly.

Why it helps:

- cleanup becomes one deliberate action
- exploration stays visually separate from product UI
- you can use consistent z-index and pointer-event rules
- you can make all annotations feel obviously temporary

A good overlay layer often includes:

- element outlines or shaded regions
- short text bubbles
- numbered callouts
- question markers
- labels for state, flow, or ownership

Keep the language short. A bubble that says `hypothesis: stale derived state` is easier to react to than a paragraph.

## 5. Make the exploration collaborative

This is co-exploration, not one-way narration.

Good collaboration moves:

- ask the human to react to a callout number instead of a paragraph
- move bubbles around while discussing which interpretation fits better
- rename a label together until it matches the human's mental model
- keep two competing explanations visible at once
- delete notes that no longer help
- add a fresh bubble when the human introduces a new distinction

Useful prompts during the session:

- Does callout 2 describe the thing that feels wrong?
- Should these two bubbles be merged or kept separate?
- Which label matches the screen better: loading, waiting, or blocked?
- If we reopen this panel, does the same explanation still fit?

The point is to let the screen carry some of the conversation load.

## 6. Treat transient UI as part of the investigation

Menus, modals, popovers, and hover states are often where understanding breaks down.

When exploring them:

- open them using the normal user path when possible
- close them intentionally, then reopen them to compare state and timing
- anchor notes outside the transient container if the container is frequently destroyed and recreated
- avoid confusing cleanup of your own overlays with the product behavior you are trying to observe

If overlap is likely, make annotation bubbles draggable early. It is a small investment that keeps the session from turning into a layout wrestling match.

## 7. Synthesize while the evidence is visible

Before cleanup, translate the exploration into a usable outcome.

A compact synthesis usually includes:

- confirmed observations
- rejected hypotheses
- open questions that still need data
- the most likely next code-level move
- anything the human and the agent now understand differently than at the start

This is often the moment when a vague bug report becomes a clear bug statement, or a fuzzy feature idea becomes a specific interaction proposal.

## 8. Clean up deliberately

Leave the page clean.

Recommended cleanup order:

1. remove interactive bubbles and drag listeners
2. remove highlights and temporary overlay nodes
3. restore any inline styles or mutated attributes on real elements
4. close or reopen transient UI intentionally if the session changed it
5. confirm the app is back at a sensible baseline

A clean exit matters. It keeps the next debugging or design step trustworthy.

## Heuristics that tend to work

- Start with one or two annotations, not ten
- Prefer short labels over dense prose
- Number callouts when a conversation is branching
- Use explicit status words such as `observed`, `hypothesis`, and `question`
- Make draggable annotations the default on dense screens
- Synthesize before the screen gets too crowded
- Remove stale notes as soon as they stop earning their keep
