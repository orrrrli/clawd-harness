# AI Engineering Stack

A personal Claude Code harness: a 6-agent team, 21 skills and the scripts that
wire them into any project. Clone it once, run one script per machine and one
per project, and every Claude Code session works the same way, with the same
rules, the same reviewers and the same delivery loop.

There is no application here. It is markdown and bash.

**Claude Code only.** Support for Windsurf, OpenCode and other editors was
removed. Everything targets Claude Code's own conventions (`.claude/skills/`,
`~/.claude/agents/`, root `CLAUDE.md`).

```
  ~/.claude/  (global layer, once per machine)        your-project/  (per project)
  ┌──────────────────────────────────────┐            ┌──────────────────────────────────┐
  │ agents/   -> global/agents/          │            │ .claude/skills/<name> -> skills/  │
  │ rules/    -> global/rules/           │            │                                   │
  │ reference/ -> global/reference/      │            │                                   │
  │ skills/   -> 8 everyday skills       │            │   (filtered by --stack)           │
  │ settings.json  agent: architect      │            │ CLAUDE.md + .claude/ context tree │
  │ behavior.md, statusline-command.sh   │            │ core.hooksPath -> githooks/       │
  │                                      │            │   (commit-msg, post-checkout)     │
  └──────────────────────────────────────┘            └──────────────────────────────────┘
          harness.sh --global                                 harness.sh <dir>
```

## Contents

- [Quick start](#quick-start)
- [What's inside](#whats-inside): agents, skills
- [Global layer](#global-layer-once-per-machine)
- [Cloud sessions](#cloud-sessions-claudeaicode)
- [Per-project installation](#per-project-installation)
- [Tooling](#tooling)
- [Roadmap](#roadmap)
- [Credits and sources](#credits-and-sources)
- [Key files](#key-files)

## Quick start

```bash
git clone <this-repo> ~/dev/personal/clawd-harness

# Once per machine
~/dev/personal/clawd-harness/harness.sh --global

# Once per project
~/dev/personal/clawd-harness/harness.sh ~/dev/my-app --stack=web

# After a git pull: relink only, settings untouched
~/dev/personal/clawd-harness/harness.sh --global --update
~/dev/personal/clawd-harness/harness.sh ~/dev/my-app --update
```

Then open Claude Code in the project and run `/fill-context`.

## What's inside

### Agents

Installed at user level by `harness.sh --global` (`global/agents/`). By default
the main session runs as `software-architect`, which writes the feature code and
dispatches the rest as subagents: one prompt in, one report back.

For visual work, `claude-design` starts a `ui-designer` session instead. It is a
shell alias, kept outside this repo (for example in `~/.zshrc`):

```bash
alias claude-design="claude --agent ui-designer --settings '{\"enabledPlugins\":{\"ponytail@ponytail\":false}}'"
```

The alias turns the ponytail plugin off for that session only. Setting
`PONYTAIL_DEFAULT_MODE=off` instead would delete the global
`~/.claude/.ponytail-active` flag, and a code session running in parallel would
lose ponytail in its subagents.

| Agent | Role |
|-------|------|
| **software-architect** | Main session. Designs, implements, routes work to the others |
| **business-analyst** | Vague ask to spec plus Given/When/Then acceptance criteria |
| **code-reviewer** | Read-only. Reviews a diff against the AC and a code-quality spec |
| **security-auditor** | Read-only. Critical/high issues on auth and untrusted input |
| **debugger** | Root cause of a failing test or wrong behavior, minimal fix |
| **ui-designer** | Main session for visual work (pen.dev, Figma, visual frontend). Never a subagent |

### Skills

21 skills across 3 categories. Each category directory has its own README:
[engineering](./skills/engineering/README.md), [ui](./skills/ui/README.md),
[productivity](./skills/productivity/README.md).
The **Origin** column is detailed in [Credits and sources](#credits-and-sources).

| Skill | Stacks | What it does | Origin |
|-------|--------|--------------|--------|
| **spec-apply** | all | Implements a GitHub Story across every layer in one cycle (its Tasks are the checklist): explore, propose, apply, verify, commit, PR | Own |
| **spec-verify** | all | Checks an implementation against its acceptance criteria in a fresh code-reviewer and, in full mode, a browser check against the real stack | Own |
| **pr-body** | all | Writes a PR title and body: sections, length and writing rules | Own |
| **prd-to-github-backlog** | all | PRD to GitHub Project: epics, vertical-slice (`fullstack`) stories, tasks per area, sprints, estimates | Own |
| **fill-context** | all | Scans the codebase and interviews you to write the `.claude/` context tree | Own |
| **context-sync** | all | Proposes moving the engram notes saved since the last run into the `.claude/` context files, one approved diff per file; `audit [Nw]` proposes code shapes repeated in recent commits as anti-patterns | Own |
| **prompt-rewrite** | all | Audits a skill, agent or prompt against Anthropic's prompting docs | Adapted |
| **tdd** | all | Red-green-refactor loop | mattpocock/skills |
| **diagnose** | all | Reproduce, minimise, hypothesise, instrument, fix, regression-test | mattpocock/skills |
| **improve-codebase-architecture** | all | Finds deepening opportunities using the .claude/ tree and engram; Artifact report | mattpocock/skills |
| **migrate-module** | all | Maps a legacy codebase into ordered modules, then ports one module at a time with the legacy code as the spec: coverage-checked inventory, one approval, test-first capabilities, golden cases from the legacy functions | Own |
| **audit-layer-boundaries** | web | Scans for the three violations that break the layer contract | Own |
| **dotnet-clean-architecture** | dotnet | Author or audit a vertical slice in an ASP.NET Core Clean Architecture + CQRS codebase | Own |
| **android-clean-architecture** | android | Clean Architecture patterns and a layer scan for Android/KMP | affaan-m/everything-claude-code |
| **project-bootstrap** | dotnet | Skeleton plus one vertical slice end to end | Own |
| **write-swift** | ios | Modern Swift: value types, Swift 6 concurrency, generics, Swift Testing | emilkowalski/skills |
| **apple-design** | ios | Apple's rules for static iOS screens: materials, text styles, accessibility, the eight principles | Adapted |
| **swiftui-motion** | ios | SwiftUI motion in decision order: gate, spring, interruption, drag handoff, haptics, Reduce Motion | Adapted |
| **grill-me** | all | Interviews you about a plan until every branch is resolved | mattpocock/skills |
| **handoff** | all | Session handoff document, copied to the clipboard | Own |
| **blind-pick** | all | Options for a hard-to-reverse decision argue against each other; blind judges pick the winner | Own |

`ponytail` and `i-have-adhd` are not vendored here. They are installed as Claude
Code plugins, so they update from upstream; neither reaches cloud sessions.
`i-have-adhd` ([ayghri/i-have-adhd](https://github.com/ayghri/i-have-adhd), MIT)
shapes replies for an ADHD reader: next action first, numbered steps, state
restated every turn. Invoke it with `/i-have-adhd`; `stop adhd mode` turns it off.
It replaced the vendored `caveman`.

#### From PRD to merged slice

Work is cut in vertical slices: one Story is one behavior the user can use, built
across db, backend and frontend together. The spec is that Story's Given/When/Then
acceptance criteria on GitHub.

```
PRD
  -> prd-to-github-backlog   Epics -> fullstack Stories (FS-<EPIC>-<n>) -> Tasks, each with its area
  -> spec-apply <STORY>      one worktree, one cycle across every layer, one commit
  -> spec-verify             AC, code quality, existing suite; e2e + browser check on the real stack
  -> one PR per Story        draft with deferred-checks in light mode, ready after a full-mode run
```

- A feature is one `fullstack` Story, never a backend Story plus a frontend Story.
  `backend`/`frontend` Stories are only for work with no other side (foundation, a job).
- Every `fullstack` Story has at least one criterion the user observes in the UI.
- A Story bigger than L is split into thinner slices by behavior (email sign-in, then
  OAuth), never by layer. spec-apply refuses an XL Story.
- Design Stories stay separate: they run in a `claude-design` session.
- All of it lives in one GitHub Project. Filter by `area:*` labels to see one layer.

#### How spec-apply writes code

The spec drives the work. spec-apply writes no new tests: it keeps the existing suite green
and spec-verify checks each AC against the code.

```
Story AC (Given/When/Then, approved)          business-analyst drafts them if missing
  -> Propose     one plan for every layer + the contract + one behavior line per AC   STOP for approval
  -> Apply       the implementer writes the code (ponytail ladder), never edits a test
  -> Verify      spec-verify runs the suite and checks each AC with file:line evidence
```

**Runtime modes.** `full` unless you say otherwise. The last word of the command picks the
mode for that one run (`/spec-apply 475 light`, `/spec-verify 475 light`); without it,
`~/.claude/runtime-mode` decides, and a missing file means `full`.

- `light`, for when the machine is busy with other work (simulators, JVM backends):
  no stack is started. Unit, component and integration tests still run, plus the
  review. The e2e tests and the browser check are marked
  `~ DEFERRED`, and the Story's PR opens as a draft labeled `deferred-checks`, with
  its Tasks still open.
- `full`: each Story worktree runs its own stack (its own Postgres container and
  ports, from `.env.worktree`), so 2-3 Stories verify in parallel. Running
  `/spec-apply <STORY_ID>` on a Story with a `deferred-checks` draft only runs the
  slice checks. When they pass, it marks the PR ready and closes the Tasks.

Change the default with `echo light > ~/.claude/runtime-mode` (or `full`); pass the word on the
command to override it for one run.

One Story is one cycle across db, backend and frontend. Its Task sub-issues are the checklist
the plan must cover, and are closed together at the end. An XL Story stops before any code
with a proposed split into thinner slices, since the Story's size is the size of the diff
spec-verify reviews.

1. **The implementer cannot buy a green run.** It never edits a test; Verify fails if
   `git diff` shows one changed. A test that looks wrong stops the run and goes to you, since
   it usually means an ambiguous AC.
2. **Propose names responsibilities.** Each one (business rule, persistence, security,
   external call, presentation) gets a place: an existing component, a new one with a reason,
   or a framework capability. This is what stops a credential check written as a bare `if`.
`tdd` stays a separate skill for test-first work outside a Story.

## Global layer (once per machine)

```bash
~/dev/personal/clawd-harness/harness.sh --global            # full setup
~/dev/personal/clawd-harness/harness.sh --global --update   # links only: agents, rules, behavior, skills, statusline
```

- Symlinks `~/.claude/agents` to `global/agents/`.
  An existing `~/.claude/agents` directory is moved to `agents.bak-<timestamp>`.
- Symlinks `~/.claude/rules` to `global/rules/`, the same way. Each file holds the code
  anti-patterns of one stack (`code.md` for every language, `web.md`, `dotnet.md`, `ios.md`,
  `kotlin-spring.md`) and loads only when Claude reads a file its `paths:` glob matches.
- Symlinks `~/.claude/reference` to `global/reference/`. It holds the full anti-pattern catalog
  per stack; only `code-reviewer` reads it, at review time.
- Symlinks `~/.claude/behavior.md` to `global/behavior.md`. An existing file is
  moved to `behavior.md.bak-<timestamp>`. Prints a hint when `~/.claude/CLAUDE.md`
  has no `@behavior.md` line to load it.
- Symlinks the skills every session needs into `~/.claude/skills`: context-sync, fill-context,
  prd-to-github-backlog, prompt-rewrite, spec-apply, spec-verify, blind-pick, grill-me, handoff. Stale links
  are replaced; a real directory with the same name is skipped.
- Sets `"agent": "software-architect"` in `~/.claude/settings.json` with `jq`,
  so sessions run as the architect by default (`claude-design` overrides it). Other keys are left untouched.
- Merges the guardrail rules from `global/permissions.json` into
  `permissions.deny`/`ask` (see Guardrails). Only adds the missing ones, after
  yours; never removes or reorders a rule.
- Symlinks `~/.claude/statusline-command.sh` to `global/` (repo, branch, PR,
  running agent, model, context and rate limits; needs a Nerd Font) and sets
  `statusLine` only when none is configured. A `refreshInterval` of `3000` is
  rewritten to `3`, since the value is in seconds.
- Prints the `claude mcp add` commands for context7 and GitHub. Run them by hand:
  the tokens live in `~/.claude.json` and never in this repo.
- Checks engram and ego-browser and prints their install commands when missing.

Safe to re-run. Agents update with `git pull`, since they are a symlink.

### Guardrails (user level, installed by `harness.sh --global`)

The rules live in `global/permissions.json` and `harness.sh --global` merges them
into `~/.claude/settings.json`. Claude Code enforces them before a tool runs,
whatever the model decides, and at no cost per call (no process, unlike a hook).
To change one, edit `global/permissions.json` and re-run the script. Removing a
rule from the file does not remove it from a machine that already has it: delete
it from `settings.json` by hand.

- **No Bash sandbox.** Removed: it broke `pbcopy` (`/handoff`) and other projects.
  Permission rules are the only barrier left.
- **Deny rules** in `~/.claude/settings.json`: `Read`/`Edit` of `.env*` anywhere
  (`//**/.env*`) and of `~/.ssh/**`; `git push --force`/`-f`, including the
  `git -C <dir>` form; `rm -rf /*` and `rm -rf ~*`.
- **Ask rules** for commands that destroy uncommitted work: `git reset --hard`,
  `clean -f`, `branch -D`, `checkout .`, `restore .`, each with its `git -C` form.
  Also for adding a dependency: `npm install`/`i`/`add`, `pnpm add`,
  `dotnet add package`, `brew install`.
- Commit messages are checked by the git `commit-msg` hook that init installs
  per project (see "Commit message hook" below), not by a Claude Code hook.

Known gaps:

- `Read`/`Edit` rules cover only those tools. `cat .env` from Bash is not
  blocked; the risk is accepted.
- Bash rules match the start of the command text. Every rule needs a `git -C`
  variant, because the agent is told to use `git -C` instead of `cd`.
- The `block-dangerous-git` hook (see "Optional Claude Code hooks") is not used
  here: it blocks every `git push`, which `spec-apply` needs to open PRs. It
  stays as the opt-in for setups that want a hard block instead of ask rules.

### Optional Claude Code hooks

Scripts in `global/claude-hooks/`. Nothing installs them: no script in this
repo writes a `hooks` key (init leaves `"hooks": {}` empty). You opt in per
project or per machine by pointing a settings file at the script here, the
same way repos point at the commit-msg hook. Never copy it: `git pull` here
updates every place that uses it.

| Hook | Event | Blocks | Cost per call | Scope |
|------|-------|--------|---------------|-------|
| `block-dangerous-git.sh` | `PreToolUse` / `Bash` | `git push` (every form), `reset --hard`, `clean -f`, `branch -D`, `checkout .`, `restore .`, `switch -f`, `stash drop/clear`; also through `git -C`, `bash -c`, `$(...)`, inline aliases and chains. Fails closed: no `jq` or unreadable input blocks every Bash call | One `jq` plus a bash parse of the command | Per machine or project. Not with `spec-apply`, which pushes |
| `merge-gate.sh` | `PreToolUse` / `Bash` | `gh pr merge` called as a command (at line start or after `;` `&` `\|` `(`), unless `gh pr checks` is all green (pending, red, no checks or unknown PR are blocked). The words inside a PR body or heredoc don't trigger it | One `jq`; `gh` only on a merge | Per project, and only where the repo has CI: with no checks it blocks every merge |

Wire one in `.claude/settings.local.json` (project) or `~/.claude/settings.json`
(machine). Merge into an existing `hooks.PreToolUse` array, don't replace it:

```json
{
  "hooks": {
    "PreToolUse": [
      {
        "matcher": "Bash",
        "hooks": [
          { "type": "command", "command": "~/dev/personal/clawd-harness/global/claude-hooks/merge-gate.sh" }
        ]
      }
    ]
  }
}
```

- Exit 2 blocks the tool call and shows stderr to Claude. Any other non-zero
  exit lets the command run, so a hook that crashes fails open.
- Project settings come from the folder the session starts in: a session
  opened inside a sub-repo doesn't get the hook. Editing the settings file
  applies to sessions already open too (seen on 2026-10-15), so a bug in a new
  hook hits the session you're working in at once.
- Every `PreToolUse` on `Bash` runs on every command. A new hook must exit at
  its first check when the command isn't its business, and its cost goes in
  the table above.
- Checks, each exits 1 on any failing case:
  `bash global/claude-hooks/test-block-dangerous-git.sh` and
  `bash global/claude-hooks/test-merge-gate.sh <org>/<repo> <green-pr>` (needs `gh`
  signed in). Run them from a file, not by typing the cases in a Bash call: an
  active hook reads that command line and blocks it.

## Cloud sessions (claude.ai/code)

A cloud session runs in a fresh Ubuntu VM with only the repo cloned. It loads
the repo's `CLAUDE.md`, `.claude/` and `.mcp.json`, and nothing from your
`~/.claude`: no user-level agents, skills, settings, plugins or MCP servers
([docs](https://code.claude.com/docs/en/cloud-environments.md)).

The environment's setup script fills that gap. It runs as root before Claude
starts, clones this repo, runs `harness.sh --global`, and writes your user-level
`CLAUDE.md` plus the files it imports with `@`.

Setup, once per environment:

1. Install the Claude GitHub App on the repos you'll work in (or run
   `/web-setup` in the CLI).
2. Generate the script: `./global/build-cloud-setup.sh | pbcopy`
3. In claude.ai/code, open the environment settings, keep network access on
   `Trusted`, and paste the script as the setup script.
4. Open a session and check: `ls ~/.claude/agents ~/.claude/*.md`, and ask it
   to quote the first line of its system prompt. It should say it is the
   `software-architect`.

- The output embeds your personal files (name, email, rules). It goes into the
  environment config, never into this repo, which is public.
- Rerun step 2 and paste again after you change `persona.md`, `workflows.md`
  or any file `CLAUDE.md` imports. The script holds a copy, not a link.
- The VM caches the setup for about 7 days. A change merged here reaches cloud
  sessions only when that cache rebuilds. Editing the setup script (even a
  comment) forces it.
- Seen working on 2026-10-16: the session runs as `root` (`HOME=/root`), and
  `"agent": "software-architect"` in the written `settings.json` is honored.
- `RTK.md` is skipped. These don't reach the cloud at all: plugins (engram,
  ponytail), `rtk`, the NotchBuddy statusline and local MCP servers.
  Cloud sessions have no memory between sessions.

## Per-project installation

Use `harness.sh` rather than symlinking by hand. It wires the symlinks, the
context tree, the gitignore entries, and the commit-msg hook in one pass.

```bash
# Web / Next.js project
~/dev/personal/clawd-harness/harness.sh ~/dev/my-app --stack=web

# .NET Clean Architecture project
~/dev/personal/clawd-harness/harness.sh ~/dev/my-api --stack=dotnet

# Android / Kotlin project
~/dev/personal/clawd-harness/harness.sh ~/dev/my-app --stack=android

# iOS / SwiftUI project
~/dev/personal/clawd-harness/harness.sh ~/dev/my-app --stack=ios

# Monorepo: .NET API + React frontend
~/dev/personal/clawd-harness/harness.sh ~/dev/my-app --stack=web,dotnet
```

### `--stack`: install only what the project needs

Every skill declares a `stacks:` field in its frontmatter, and `harness.sh`
links only the matching ones. An Android project has no use for
`audit-layer-boundaries`. Agents are not per project: see Global layer.

| `--stack` | skills |
|-----------|--------|
| `web`     | 13 |
| `dotnet`  | 14 |
| `android` | 13 |
| `ios`     | 15 |
| `all`     | 19 |
| `web,dotnet` | 15 (union) |

A monorepo passes a comma list (`--stack=web,dotnet` for a .NET API and a React
frontend in one repo) and gets the union of those stacks, plus the web-only
settings (pnpm) when `web` is in the list. `all` cannot be combined.

Omitting the flag installs everything (`all`). When `dotnet` is in the list, it also
links the external repo `~/dev/oss/dotnet-clean-architecture-skills` into
`.claude/commands/dotnet` and `.claude/recipes`, so clone it there first.

### `--update`: pick up new skills after a `git pull`

The first run records the stacks in `.claude/harness-stack` (gitignored).
`harness.sh <dir> --update` reads it and only relinks: new skills get linked,
deleted ones are unlinked, and new links get their `.gitignore` line. It never
touches the context tree, `CLAUDE.md`, `.claude/settings.json` or the commit hook.
A project set up before this file existed needs `--stack` once:
`harness.sh <dir> --update --stack=web`.

### Commit message hook

The hook lives only here, in `global/githooks/commit-msg`. Init points the
project at it with local git config, so nothing is copied or committed into
the work repo:

```bash
git config core.hooksPath ~/dev/personal/clawd-harness/global/githooks
```

The hook rejects a subject that is neither conventional (`fix(scope): ...`) nor
ticket-first (`PROJ-123: ...`). It is POSIX `sh` plus `grep -E`.

- It enforces your own commits on this machine, not the team's. Teammates
  and CI never see it.
- For a repo not set up by init (client or team repo), run the `git config`
  line above in it. `git pull` here updates the hook for every repo at once.
- Init does not change `core.hooksPath` when the repo already sets one (husky)
  or has live scripts in `.git/hooks/`, since the switch would disable them.
- Not a git repo yet: init skips the hook. Run `git init`, then init again.
- Undo in a repo: `git config --unset core.hooksPath`.

### Worktree hook

`core.hooksPath` points at the whole `global/githooks/` directory, so
`global/githooks/post-checkout` runs too. It acts only on `git worktree add`
(git passes an all-zero previous ref then). It symlinks the main checkout's
ignored `CLAUDE.md`, `.claude`, `*/CLAUDE.md` and `docs/brain` into the new
worktree, so every worktree shares one copy of the harness. It links the ignored
env files too (`.env`, `.env.local`, `apps/api/.env`, any `.env.*`), so the app
starts in the worktree for e2e tests and the browser check. A tracked
`.env.example` is already there and is left alone.

It also writes `.env.worktree` (never linked, excluded through `.git/info/exclude`)
with a slot of its own, ports that are free on the whole machine, and a compose
project name, so 2-3 Story stacks run side by side in full mode:

```
COMPOSE_PROJECT_NAME=<repo>-feat-fs-auth-1   # own containers and Postgres volume
WT_SLOT=1
WT_DB_PORT=15433    # 15432 + slot
WT_API_PORT=18001   # 18000 + slot
WT_WEB_PORT=13001   # 13000 + slot
```

A slot whose ports are taken (a work project's Postgres, another worktree) is
skipped. The project reads the values with defaults, so the main checkout keeps
its usual ports: `"${WT_DB_PORT:-5432}:5432"` in compose, `${WT_API_PORT:-5000}`
in the API's port setting. Detached worktrees (spec-verify's scratch copies)
get no file.

- A `.claude/` ignore rule with a trailing slash does not match the symlink, so
  git sees it as untracked. Write the rule as `.claude`, without the slash.
- Git has no hook for `git worktree remove`, and Orca does not stop containers. Before
  deleting a Story worktree, stop its containers and drop its volume
  (`docker compose -p <COMPOSE_PROJECT_NAME> down -v`). spec-apply's final report gives
  the command after a full-mode run.

### After init

1. Open Claude Code in the project and run `/fill-context`. It scans the codebase,
   asks what the code cannot tell it, and writes the `.claude/` context tree with
   the root `CLAUDE.md` as its index.
2. For a brand-new project, `/project-bootstrap` scaffolds the skeleton plus one
   vertical slice end to end.

### What gets committed

The context tree is team-shared instructions, so it belongs in source control.
The generated `.gitignore` excludes only what is machine-local or a symlink
into this stack:

| Committed | Ignored |
|-----------|---------|
| `CLAUDE.md` | `.claude/skills/<skill>` (one symlink per skill) |
| `.claude/business/`, `architecture/`, `domains/`, `engineering/` | `graphify-out/` |
| | `.claude/commands/dotnet`, `.claude/recipes` (dotnet init only) |
| `.claude/settings.json` | `.claude/settings.local.json` |
| `design/CLAUDE.md` and the design file (`frame-builder` rules; created from `skills/ui/frame-builder/project-template.md`) | |

> [!IMPORTANT]
> Projects initialized before this change have a bare `.claude/` line in their
> `.gitignore`, which keeps the whole tree out of git. `harness.sh` detects it
> and tells you, but cannot fix it — a `.gitignore` entry added later cannot
> override a broader one already there. Remove the `.claude/` line by hand, then
> `git add .claude`.

> The index lives in the root `CLAUDE.md`, not `.claude/CLAUDE.md`. Claude Code
> auto-loads a project CLAUDE.md from either location, so the rule is not about
> which one gets read — it is about keeping one file instead of two that drift
> apart. The root is the convention and the one visible on clone.
>
> The files it links to (`.claude/business/*.md`, etc.) are read on demand, when
> a task leads Claude to them.

## Tooling

Seven tools sit around this stack. They solve different problems and none
replaces another.

| Tool | Version | What it does |
|------|---------|--------------|
| **rtk** | 0.47 | CLI proxy that filters and summarizes command output *before* it reaches the context. `git`, `ls`, `find`, `rg`, `docker`, `dotnet`, `pnpm` and friends get rewritten transparently by a hook. 60-90% fewer tokens on routine dev operations. |
| **headroom** | 0.37 | Context optimization layer for LLM applications — a proxy that compresses traffic to the model, plus stored memories and a savings dashboard (`headroom savings`, `headroom dashboard`). |
| **[engram](https://github.com/Gentleman-Programming/engram)** | 3.0 | Project memory: decisions, bugs, patterns and ticket state, through MCP (`mem_search`, `mem_save`). `code-reviewer`, `debugger` and `security-auditor` search it before working and save confirmed findings. |
| **[ego-browser](https://github.com/citrolabs/ego-lite)** | 2.0 | Browser for agents (ego lite app + skill, macOS). `spec-verify` uses it in web projects to check acceptance criteria that are visible in the UI; without it those criteria stay `~ PARTIAL`. Install: `npx skills add citrolabs/ego-lite -g -a claude-code`. |
| **[graphify](https://github.com/Graphify-Labs/graphify)** | 0.8 | Turns a codebase into a queryable knowledge graph — tree-sitter AST parsing across 37 languages, plus docs, SQL and PDFs. Ask `graphify query "..."` instead of grepping; `path A B` traces how two things connect, `affected X` finds what a change breaks. |
| **[ui-ux-pro-max](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill)** | 2.13 | Local design database (font pairings, palettes, UX rules, SwiftUI guidelines) with a stdlib-only Python search script. Install as a plugin, one command at a time: `/plugin marketplace add nextlevelbuilder/ui-ux-pro-max-skill`, then `/plugin install ui-ux-pro-max@ui-ux-pro-max-skill`. |

`rtk` trims what the tools send; `headroom` trims what reaches the model;
`engram` remembers what happened in each project; `graphify` answers questions
the code can already answer, so the context tree does not have to. See
`PERSISTENT-MEMORY.md` for the memory split and the engram setup.

Graphify writes to `graphify-out/` (`graph.json`, `graph.html`, and a
`GRAPH_REPORT.md` naming the god nodes — the entities everything else touches).
Every edge is tagged `EXTRACTED` when it is explicit in the source or
`INFERRED` when graphify resolved it, so derived structure stays separable from
fact. It runs offline for code; LLM calls happen only for the semantic pass over
docs and media. Keep `graphify-out/` out of version control.

## Roadmap

Pending, in order:

1. **Telemetry.** `tools/telemetry.py` (Python stdlib, no deps) reading
   `~/.claude/projects/*/*.jsonl`: skills fired (and never fired), agents
   dispatched, failed tool calls, tokens per project. Complements
   `rtk gain` (token savings). Its
   output decides which plugins and skills to prune.
2. **Evals.** A fixture repo with seeded bugs; run `code-reviewer` headless
   (`claude -p --output-format json`) three times and score bugs found against
   the bare model. Then `spec-apply` on a Story with pre-written tests. Re-run
   after every prompt rewrite of an agent.

Small cleanups:

- Linux and Windows support for `harness.sh`, the statusline and hooks:
  issue #3.
- Decide whether the commit-msg hook accepts a `release:` type. Today it
  rejects it.
- Repos that use husky skip the stack hook (init leaves `core.hooksPath`
  alone). Wire `global/githooks/commit-msg` from `.husky/` where it matters.

## Credits and sources

This stack stands on other people's work. Vendored skills keep their upstream
structure; adapted ones say in their own file what changed and why.

### Skills taken from upstream

| Source | License | What we took |
|--------|---------|--------------|
| [mattpocock/skills](https://github.com/mattpocock/skills) | MIT | `tdd`, `diagnose` (upstream now `diagnosing-bugs`), `improve-codebase-architecture` (resynced with commit `49dd158`, read 2026-10-17; reads the `.claude/` tree instead of CONTEXT.md, records rejections in engram instead of ADRs, reports as an Artifact), `grill-me`, and `global/claude-hooks/block-dangerous-git.sh` (from its `git-guardrails-claude-code` skill; the skill wrapper was dropped) |
| [emilkowalski/skills](https://github.com/emilkowalski/skills) | MIT | `write-swift`, commit `e8a175d`, read 2026-10-09. Its license ships in [skills/engineering/write-swift/LICENSE](./skills/engineering/write-swift/LICENSE). Only change: the `stacks:` field |
| [affaan-m/everything-claude-code](https://github.com/affaan-m/everything-claude-code) | MIT | `android-clean-architecture`. Changes: added the `stacks:` field and the Process section, dropped references to skills we do not have |

### Inspiration and adapted rules

| Source | Used in | What we took |
|--------|---------|--------------|
| [mattpocock/skills](https://github.com/mattpocock/skills) | The own skills | The skill format: one focused job, a trigger-first `description`, short imperative steps |
| [NeoLabHQ/context-engineering-kit](https://github.com/NeoLabHQ/context-engineering-kit/tree/master/agents) | `global/agents/` | Role split and reviewer discipline (architect, business-analyst, code-reviewer, security-auditor). Left out its threat prompting and its developer/tech-lead split. Details in `software-architect.md` |
| [rubentanahara/claude-code-config-devtalk](https://github.com/rubentanahara/claude-code-config-devtalk) | `prompt-rewrite` | Skill structure, minus two rules that conflict with Anthropic's docs |
| [Anthropic prompting best practices](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/claude-prompting-best-practices) | `prompt-rewrite`, all agents | The rules every prompt is checked against |
| [emilkowalski/skills](https://github.com/emilkowalski/skills) | `apple-design`, `swiftui-motion` | `apple-design` and `animate`, rewritten for iOS and SwiftUI. Details in [skills/ui/README.md](./skills/ui/README.md) |
| John Ousterhout, *A Philosophy of Software Design* | `improve-codebase-architecture` | "Design It Twice" for exploring alternative interfaces |

### Tools

[rtk](https://github.com/rtk-ai/rtk), headroom,
[engram](https://github.com/Gentleman-Programming/engram),
[ego-browser](https://github.com/citrolabs/ego-lite),
[graphify](https://github.com/Graphify-Labs/graphify),
[ui-ux-pro-max](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill)
and the `ponytail` and [`i-have-adhd`](https://github.com/ayghri/i-have-adhd) plugins. See [Tooling](#tooling).

## Key files

| File | Purpose |
|------|---------|
| `global/permissions.json` | Guardrail deny/ask rules, merged into `~/.claude/settings.json` by `harness.sh --global` |
| `global/build-cloud-setup.sh` | Prints the setup script for a claude.ai/code cloud environment |
| `harness.sh` | The only installer: project setup (`--stack` aware), `--global` for the user level, `--update` to relink only |
| `global/agents/` | The 6-agent team |
| `global/githooks/commit-msg` | Commit message hook, referenced via `core.hooksPath` |
| `global/githooks/post-checkout` | Links the local Claude harness and ignored `.env*` files into new worktrees, same `core.hooksPath` |
| `global/claude-hooks/` | Optional Claude Code hooks, opt-in, referenced from settings |
| `global/statusline-command.sh` | Fallback statusline, linked by `harness.sh --global`, used only when none is configured |
| `~/.claude/runtime-mode` | Not in the repo. `light` or `full` default for spec-apply and spec-verify; missing = `full`. A trailing word on the command overrides it for one run |
| `global/behavior.md` | How the agent writes and acts, linked as `~/.claude/behavior.md` by `harness.sh --global` |
| `global/rules/` | Path-scoped code anti-patterns per stack, linked as `~/.claude/rules` by `harness.sh --global`; 10 lines per file |
| `global/reference/anti-patterns/` | Full anti-pattern catalog per stack, linked as `~/.claude/reference`; read by `code-reviewer` only |
| `PERSISTENT-MEMORY.md` | Auto memory + engram memory guide |
