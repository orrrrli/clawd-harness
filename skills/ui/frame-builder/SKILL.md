---
name: frame-builder
stacks: [all]
description: Build app screens as frames in a design file (OpenPencil, Figma, pen.dev) through a fixed loop - intake, references, brief, three variants with every state, the user picks one, then rounds of independent judges score it until it reaches a quality bar, and the result is marked ready for dev. Use when designing a new screen or redesigning one in a design tool, or when the user says "frame-builder", "diseña la pantalla", "arma los frames", "new screen design". Produces frames only; turning them into code is a separate flow.
---

# Frame builder

The standard way to design a screen. The output is a set of approved frames that a code session implements later. Nothing here writes app code.

The loop follows one idea: the agent that built a design is the worst judge of it. Quality comes from strong references, a fixed target, a score set by someone else, and enough rounds to reach it.

## Before you start

Read the repo's root `CLAUDE.md` and `design/CLAUDE.md` at the repo root. That path is fixed: every project keeps its design file and rules in `design/`, versioned with the repo.

- `design/CLAUDE.md` missing: create it from `project-template.md` next to this file, fill the placeholders with the user, and show it before designing.
- The design file has no Foundation page (color variables, type scale, spacing, components taken from the code): build it first, from the code's tokens and shared components, and have the user approve it. No screen is designed without Foundation; screens built on ad-hoc values are where slop comes from.

The project file decides the design file, page layout, section names, where images must live for the tool to read them, the "ready" status and how the design is versioned. This skill decides the loop. When they clash on a tool or file detail, the project file wins.

**One writer.** Only this session edits the design file. Undo and redo in design tools act on the whole document, so a second writer loses work. Judges and helpers read exported images or code; they never get design-tool write access.

## Two entry points

- **New screen**: no frames exist yet. Run every step.
- **Existing frames**: the screen or flow is already drawn in the design file (a mock, an earlier pass). Steps 0 and 1 still run. Then skip 2-5: the existing frames are the chosen variant, and step 4's state and viewport list becomes a gap check (add what is missing, keep what is there). Go to step 6. Ask for three variants only if the user wants a new direction.

## 0. Intake (one round of questions)

Ask everything at once, then wait:

1. Which screen, and which module or area it belongs to. New, or already drawn (which frames)?
2. Who uses it and the task they come to do. One sentence.
3. Where the data comes from: spec, story, domain doc. Fields shown on the screen must exist there.
4. References: images, URLs or existing screens the user likes. Aim for 9-12. Is any of them the design to match closely (the target), or are all of them inspiration?
5. Quality bar: the judge score to reach, out of 10. Default 9.2.
6. Time budget and usage limit. Spread the rounds evenly across the budget so the work never stalls on a limit. Default when unanswered: 3 judge rounds.

Questions that come up later get asked at once; everything else, infer and say what you inferred.

## 1. Context

**Data contract.** When the screen shows or changes data from a codebase, dispatch one `software-architect` subagent, read-only, and do your own reading in parallel. Its prompt names the screen, the user task and the module, says "read only: no edits, no design-tool access", and asks for this report:

```
Endpoints: <method path - what it returns or changes>
Fields shown: <field - type - source (DTO property) - max length / format>
Derived values: <value - how it is computed, and from which data> 
States: empty, no permission, validation errors, API errors, <domain states: e.g. withdrawn, closed period>
Actions: <action - endpoint - who may run it>
Limits: pagination, sort, filters the API supports
Gaps: <what the screen seems to need that the API or domain lacks>
```

Write the contract into the notes frame on the canvas (step 3), not only in the chat: `frame-to-code` runs in another session and reads it from there.

Design against this contract. A field, state or action the screen needs but the contract lacks is never invented: it becomes a pending note on the canvas and a line in the final report. In existing frames, every element that contradicts the contract gets the same treatment.

**Current screen.** If one exists, capture it with a browser tool (load the project's browser skill) and place the captures in the project's "current" section.

## 2. References

Words barely steer a design; references do. Collect 9-12:

- The user's images: a file path, a folder of images, or a URL (capture full-page screenshots with the browser tool). Copy each into the folder the project file names for images, so the design tool can read it. An image pasted into the chat may not exist as a file: ask for its path before placing it in the design.
- Existing screens of the same product, so the new one belongs to the family.
- Fewer than 9? Propose candidates (same kind of screen: tables, detail panels, forms) and let the user approve them.

Place them in the references section. Under each, one line: what is taken from it (layout, density, type scale, spacing, color use, a specific component). Take the quality and the feel, never copy a reference whole.

If the user named a target image in the intake, it is the exception: match its layout, spacing and type as closely as possible, adapted to the product's Foundation and data contract. Mark it "Target" in the references section. The brief names it, and judges score criterion 4 against it first.

## 3. Brief

A notes frame next to the work, written from the template below. It is the target every round is judged against.

```
Screen: <name> - <module>
User and task: <one sentence>
Target: match the references' quality as closely as possible, aim for 99.9%. Done = judges >= <bar>/10.
Target image: <name, or none: references are inspiration only>
From the references: <ref -> what it gives, one line each>
Data contract: <the full report from step 1, as written by the software-architect>
States: with data, empty, loading, error, many rows / long text, <screen-specific: no permission, read-only, ...>
Viewports: desktop + phone width
Banned: see slop.md; plus <project-specific bans>
Pending (not in spec): <list or none>
Rounds: <round n: score A / score B, fixes applied>
```

## 4. Three variants

Build three variants with different directions: layout, hierarchy or density, not the same idea with other colors. Each variant has:

- Every state from the brief, as its own frame.
- Desktop and phone width.
- The project's components, variables and type scale from its foundation page. A new component is a pending note, not a silent addition.
- Realistic data from the domain: real-looking names, codes, dates. Never lorem ipsum, never round fake metrics.

Before showing them, run `slop.md` over each variant and fix what it catches. Then describe each variant in a few lines: layout, type sizes and weights, colors, spacing. This gives the user the words to ask for changes.

## 5. The user picks (STOP)

Show the three side by side. The user picks one, or asks to merge parts. Feedback must be specific: which element, what changes, how. If it is vague ("se ve raro"), describe the area back and ask which part.

Move the discarded variants to the project's archive section.

## 6. Judge rounds

Each round:

1. Export PNGs of every frame of the chosen variant (all states, both viewports), plus the references.
2. Dispatch two judges in one message, each a fresh subagent with no build history. One runs on the session's model, the other on a different one (`model: sonnet` when the session runs opus). Give each: `judge.md`, the brief text, `slop.md`, and the PNG paths. Never the design file or the build conversation.
3. Read both reports. Fix every concrete item; for each skipped item, say why.
4. Append the round to the brief: both scores and the fixes applied.

Stop when either:
- Both judges score >= the bar.
- The time or round budget runs out.
- Two rounds in a row raise neither score.

Judges more than 1 point apart: show the user both reports and let them decide which is right. Never score your own work, and never round a judge's score up. If the user says the design is at 6 when a judge says 8, the user's number is the truth: tell the judges that calibration next round.

## 7. Flows

If the screen opens dialogs, panels or multi-step actions, lay out the flow with the project's flow pattern. Flows get one judge round focused on whether each step is clear.

## 8. Hand-off

- Mark the approved frames with the project's ready status (e.g. "Ready for dev"). Notes, references and archived frames do not get it.
- Version the design file the way the project says.
- Report to the user:
  - Final score per judge and the score of every round.
  - What stayed below the bar and why.
  - Pending notes for the code session (fields, states or components the contract lacks).
  - Frame names to implement. The code flow is `frame-to-code`; it reads the data contract from the notes frame.
