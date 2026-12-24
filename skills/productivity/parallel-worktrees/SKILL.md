---
name: parallel-worktrees
description: >
  Set up and run several agent sessions working in parallel, one per git worktree, with one
  coordinator session that owns what they share (API, database, ports, the login, single-process
  tools) and the turns between them. Use when the user wants to split work across parallel
  sessions or worktrees, says "trabajo en paralelo", "parallel worktrees", "varias sesiones a la
  vez", "coordina las sesiones", or when parallel sessions start colliding (one logs out the
  other, one restarts the API, two grab the same port).
version: "1.0.0"
modes: [architect]
stacks: [all]
argument-hint: "What is being split, and into which units (modules, stories)?"
---

# Parallel worktrees

Parallel sessions fail on what they share, never on their own code. Every shared thing gets exactly one owner before the first worker starts. Workers own only their folder and their branch.

Load `orca-cli` before any Orca command. Messages between sessions go through Orca mail (`orchestration send`), never typed into a terminal.

## 1. Split check (before anything)

- One unit per worktree: one module or Story, one branch from `origin/main`, one PR. If two units touch the same files outside their folder, they are not parallel: run them in sequence.
- Name what is shared code (`src/shared/`, the UI kit, `package.json`, the backend). No worker changes it. Shared changes go in their own worktree and PR, after the user approves them.

## 2. Ownership table

Fill this table with the user before creating worktrees. A row with no owner blocks the start.

| Shared thing | Default owner | Rule for workers |
|---|---|---|
| Backend API process | coordinator, started as its own background process | never start, stop or restart it; mail the coordinator |
| Database / migrations | coordinator; migrations only with the user's OK | never run migrations |
| Dev server ports | one fixed port per worktree, `--strictPort` | only its own port; never the main checkout's |
| Login / session | one seeded test user per worktree (see section 3) | sign in only as its own user |
| Single-process tools (design editor MCP, emulator) | nobody while workers run | export what workers need (PNGs, notes) beforehand; ban the tool in the rules file |
| Dependency install with private registry | each worker, token passed only to that command | never print or write the token |
| Shared code gaps | coordinator collects them | report, never patch inside the module |

## 3. The login

Cookies are scoped by host, not port: `demo.localhost:5174` and `:5175` share them, and a new sign-in of the same user ends the other sessions.

- Best: one test user per worktree in the backend seed, with the same roles. It is backend work: its own worktree and PR, approved by the user, done BEFORE the workers start.
- Otherwise: a browser-turn lock run by the coordinator. A worker mails "need browser turn" (type question), waits for the grant, mails "turn released" after its captures. The user decides the order when more than one waits.
- Captures with mocked responses still need the session for the app shell, so they need a turn too.

## 4. Files

Write in the project's design or scratch folder, not in any worktree:

- `worktree-rules.md`: the rules every worker follows (the table above as rules, install command, ports, scope, finish steps, commit and PR format).
- `<unit>/brief-worktree.md`: one per worker. Pre-answer every gate the worker's skill would ask (inputs, quality bar, rounds) so the worker only stops on real decisions. Include its port and worktree path.
- `coordinator.md`: owners and ports, the browser-turn holder and queue, and "Shared gaps" grouped by where the fix belongs (UI kit, shared code, backend). The coordinator keeps it current.

## 5. Start order

1. Coordinator worktree and session first. It starts the shared processes and checks them (`nc -z localhost <port>`).
2. Workers next, each with `orca worktree create --agent ... --prompt` pointing at its brief and the rules file.
3. The coordinator mails each worker: who owns what, the turn protocol, and a request for its state.

If a worker already started a shared process, the coordinator takes it over: ask the worker by mail to stop it, wait for the port to free, start it as its own, tell every worker.

## 6. Coordinator loop

- Keep one `orchestration check --wait` running in the background. Mail wakes the coordinator.
- Before anything that hits every session (restart the API, grant a turn, change the seed), tell the user in one line; wait when it is a decision.
- Status for the user: next action first, then turn holder and queue, API owner, open shared gaps.
- The coordinator never edits worker code, branches or PRs, never merges, never pushes for them.

## 7. Close

- Each worker opens its own PR. The user merges.
- The coordinator proposes the shared-gap fixes as separate PRs (UI kit first, since modules carry temporary overrides that come out after it lands).
- Stop the coordinator's processes last, after every worker is done.
