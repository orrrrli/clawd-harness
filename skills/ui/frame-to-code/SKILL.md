---
name: frame-to-code
stacks: [all]
description: Implement a screen from approved design frames (status "Ready for dev", made with frame-builder) through a fixed loop - gate, intake, proposal, then the visual screen alone until independent judges score it against the frames, then the real data wiring, then verification and one review before the PR. Use when the user asks to implement, build or code a designed screen, says "frame-to-code", "implementa la pantalla", "pasa el frame al sistema", "de OpenPencil al sistema", or names frames marked Ready for dev.
---

# Frame to code

Flow 2 of 2. `frame-builder` produced approved frames; this skill turns them into the real screen. The frames are the target: the job is to match them, with real data, and to prove it with screenshots judged by someone other than the builder.

Use absolute paths and never `cd`. The repo's root `CLAUDE.md` rules (branches, PR scope, tests) apply on top of this file.

## Working folder

Keep the run's files in the folder `design/CLAUDE.md` names for temporary images (e.g. `design/.tmp/<screen>/`), ignored by git:

- `references/`: PNG of every approved frame (each state, desktop and phone).
- `rounds/r<N>/`: the app's screenshots of round N, named like the frame they match.
- `brief.md`: target, bar, data contract, states, frame to file mapping.
- `rounds.md`: per round, both judge scores, the user's score if given, and the fixes applied.

## 0. Gate and intake

Read the root `CLAUDE.md`, `design/CLAUDE.md` and the project's frontend standards.

**Gate:** every frame to implement has the "Ready for dev" status in the design file (open its page first; unopened pages look empty). Without it, stop: the screen goes back to `frame-builder`.

Then ask everything at once and wait:

1. Which frames (page and names), and whether a current screen is being replaced.
2. Quality bar: judge score to reach, out of 10. Default 9.2. The brief says "match the frames as closely as possible, aim for 99.9%": the first working version is never the end.
3. Time budget and usage limit. Spread the rounds evenly so the work never stalls on a limit. Default when unanswered: 3 rounds per phase.

After this, questions that come up are asked at once; everything else is inferred and said.

## 1. Read

- Export PNGs of every frame into `references/`.
- Read the data contract from the frame's notes ("Notas de la propuesta" or the project's equivalent): endpoints, fields, states, actions, gaps. Missing? Dispatch one read-only `software-architect` subagent to write it, with the shape `frame-builder` uses.
- Read the current screen's code, every caller, its strings and its tests.

Write `brief.md`.

## 2. Propose (STOP)

Tell the user the target `file:line` and, as tables:

- **Mapping**: frame element -> existing shared component or token. A new component is called out, never added silently.
- **Deviations**: point, frame, proposal, reason. Only real ones: a component the system lacks, a value the contract does not have, an accessibility fix.
- **Contract gaps**: anything the frames show that the API lacks. Backend work is named, not improvised.
- **Tests**: follow the project's testing rules (DIRIN: `engineering/testing.md`, "What a frontend test covers"). List which existing tests break and why; the ones that only check static copy or layout go in a delete list for the user to approve. List the new behavior tests each state needs (permissions, request sent, validation, error/empty states), never copy or layout tests.

Wait for approval. If the user wants the frame's exact value on a point, use it.

## 3. Phase A: visual screen

Build only what the user sees: the pure-props screen component, every state from the frames, with sample data shaped exactly like the contract. No fetching, no wiring, no animation. One problem at a time: the layout gets all the attention here.

Then run judge rounds (step 6) until the bar. Before each round, run `../frame-builder/slop.md` over the screen and fix what it catches.

## 4. Phase B: data wiring

Wire the screen to the real data through the project's data layer: queries, mutations, the container component, navigation, toasts.

- Every state comes from real conditions, not sample props: empty list, API error, no permission, slow response. Force each one (seeded data, a mocked response in a test, a role without access) and capture it.
- Every error the user can cause is visible, readable and says what to do.

Run one judge round on the wired screen: wiring must not move the layout away from the frames.

## 5. Phase C: animation

Pending. Not run yet; it gets defined on the first real iteration of this skill.

## 6. Judge rounds

Each round:

1. Start the app (the project's run skill or command) and capture every state at desktop and phone width with the project's browser tool, into `rounds/r<N>/`, named like the matching frame.
2. Run the design tool's pixel diff (`diff_pixels` in OpenPencil) per pair, when it has one. It points the judges at areas; it does not score.
3. Dispatch two judges in one message, fresh subagents with no build history: one on the session's model, one on another (`model: sonnet` when the session runs opus). Give each `judge.md`, `brief.md`, `../frame-builder/slop.md` and the PNG pairs. Never the code.
4. Fix every concrete item; for each skipped one, say why. Append the round to `rounds.md`.

Stop when both judges score >= the bar, the budget runs out, or two rounds in a row raise neither score.

Judges more than 1 point apart: show both reports, the user decides. Never score your own work. When the user gives a score, it overrides the judges: pass that calibration to the next round's judges.

**Feedback from the user** must name an element and a change. If it is vague, describe that area back (layout, sizes, weights, colors, spacing) so the user can name what to change. A marked-up screenshot is the best input: ask for one when words fail.

## 7. Verify

- Run the tests of what changed, then the whole frontend suite, typecheck and lint. Read the totals, not only the last line.
- Every state of the brief has runtime evidence: a screenshot from the running app. "Covered by code" is not evidence.
- Never edit, skip or weaken a test to get green. A test that looks wrong goes to the user.

## 8. Review and PR

- Dispatch `code-reviewer` once, with `security-auditor` in the same message when the screen takes user input that reaches the API or touches auth. Fix or answer every finding.
- Open the PR the way the root `CLAUDE.md` says. Its body adds: the frames implemented, a frame vs app screenshot pair per state, the score table from `rounds.md`, and what stayed below the bar and why.
