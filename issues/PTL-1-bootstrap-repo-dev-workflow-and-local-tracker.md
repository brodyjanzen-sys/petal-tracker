---
id: PTL-1
title: "Bootstrap repo, dev workflow & local tracker"
status: Todo
priority: urgent
project: foundations
milestone: "Workflow & tracker"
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

_No plan yet._

## Activity

- 2026-11-02 19:38 · brody · created in Todo
