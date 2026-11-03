---
id: PTL-1
title: "Bootstrap repo, dev workflow & local tracker"
status: Done
priority: urgent
project: foundations
milestone: M0 Seedling
labels: [infra, docs]
assignee: ios-engineer
estimate: 5
parent: null
blocked_by: []
branch: null
created: 2026-11-02
updated: 2026-11-02
---

## User story

As Brody (the owner, not a developer), I want a tidy repo, a clear ticket workflow and a local tracker I can read as plain files and view as a board, so that Claude agents can carry work from idea to merge while I approve plans and watch progress at a glance.

## Acceptance criteria

- [ ] Repo skeleton in place: README, `.gitignore`, `scripts/`, `docs/` (vision, architecture, ADRs, devlog), `Packages/`
- [ ] `tracker/` is its own git repo, ignored by the main repo, so ticket status never depends on the checked-out branch
- [ ] `scripts/tk` runs `tools/tk` with Bun (zero dependencies) from the main checkout and from any worktree under `.claude/worktrees/`
- [ ] Every mutating `tk` command appends to the issue's Activity and auto-commits inside `tracker/`
- [ ] `scripts/tk validate` passes on the seeded tracker (team, 14 projects, PTL-1 to PTL-7)
- [ ] `scripts/tk html` writes a self-contained board (Board, List, Roadmap, issue drawer) that opens from `file://`; `scripts/tk serve` adds drag-and-drop
- [ ] ADR 0002 records the local-tracker decision and `tracker/README.md` documents the file format and commands
- [ ] CLAUDE.md, `docs/TicketWorkflow.md` and the `/ticket-*` commands describe the status flow and drive it through `scripts/tk`

## QA test points

- From the main checkout **and** from a worktree under `.claude/worktrees/`, `scripts/tk ls` shows the same issues.
- `scripts/tk move PTL-n qa` updates the file, appends `status: … → QA` to Activity, and makes exactly one commit in `tracker/` (`git -C tracker log -1`).
- `--no-commit` leaves the change uncommitted (`git -C tracker status` shows it).
- `scripts/tk validate` exits 0; breaking a status name in an issue makes it exit 1 with a clear message.
- `bun test tools/tk` passes.
- Open `tracker/out/index.html` straight from Finder: board, list, roadmap and drawer work; `secret` issues stay hidden until "Show spoilers" is on.
- `git status` in the main repo never shows tracker files.

## Plan

### Approach
Keep the tracker boring and durable: markdown files with YAML frontmatter, one file per issue, a `team.yml` for the vocabulary, one file per project. `tk` is a single Bun/TypeScript CLI with no dependencies. Every write goes through one code path: take a lock, reload, change, append an Activity line, write the file atomically, commit inside `tracker/`. The board UI is generated from the same data, so files stay the source of truth.

### Files / areas
- `tools/tk/` — `tk.ts` (commands), `lib/` (model, YAML writer, markdown renderer, validation, HTML, serve), `ui/` (board HTML/CSS/JS), `tk.test.ts`
- `scripts/tk` — bash wrapper (`exec bun tools/tk/tk.ts`)
- `tracker/` — separate git repo: `team.yml`, `projects/`, `issues/`, `README.md`; `out/` ignored
- `docs/adr/0002-local-tracker.md`
- CLAUDE.md, `docs/TicketWorkflow.md`, `.claude/commands/ticket-*.md` (written alongside by the lead)

### Branch
`chore/ptl-1-bootstrap`

### QA
Run every `tk` command against the real tracker; `scripts/tk validate`; `bun test tools/tk`; generate the HTML and check it in headless Chrome (no console errors; board, drawer, list, roadmap, spoiler toggle, search); smoke-test `tk serve` with curl, including a drag-and-drop move against a scratch copy of the tracker.

### Vibe check
Chill: Brody sees calm, readable progress without learning developer tools; the board itself uses Petal's soft palette.

## Activity

- 2026-11-02 19:38 · brody · created in Todo
- 2026-11-02 19:38 · ios-engineer · plan written
- 2026-11-02 19:38 · ios-engineer · status: Todo → In Progress
- 2026-11-02 19:38 · ios-engineer · comment: Tracker is live: `scripts/tk init` created the team, 14 projects and README; seed issues PTL-1 to PTL-7 created with `tk new`. Board: `scripts/tk html` → tracker/out/index.html, or `scripts/tk serve`.
- 2026-11-02 19:46 · brody · milestone: Workflow & tracker → M0 Seedling
- 2026-11-02 21:08 · claude · comment: Merged to staging as 7c666e4 on Brody's 'commit and merge them all' (2026-11-02). Gate: tk validate ✓, tk tests 13/13 ✓, scripts syntax ✓.
- 2026-11-02 21:08 · claude · status: In Progress → Done
