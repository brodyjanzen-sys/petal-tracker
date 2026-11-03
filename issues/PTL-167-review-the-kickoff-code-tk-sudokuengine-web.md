---
id: PTL-167
title: "Review the kickoff code (tk, SudokuEngine, web) — merged before review"
status: Todo
priority: high
project: foundations
milestone: M0 Seedling
labels: [infra]
assignee: qa-playtester
estimate: 3
parent: null
blocked_by: []
branch: null
created: 2026-11-02
updated: 2026-11-02
---

## User story

As Brody, I want the code that landed at kickoff reviewed properly, because it was merged on my say-so before the usual /code-review pass ran.

## Acceptance criteria

- [ ] `/code-review` run once over `tools/tk`, `Packages/SudokuEngine` and `web/` (and `/security-review` over `tk serve`'s local HTTP endpoints and the web app's storage/import)
- [ ] Every finding fixed on a ticket branch, or consciously scoped out into a new ticket
- [ ] Findings summary recorded on this ticket

## QA test points

- After fixes: `bash scripts/swift-test.sh`, `bun test tools/tk`, `cd web && bun test && bun run build` all green.
- Vibe: chill — no surprises later

## Plan

_No plan yet._

## Activity

- 2026-11-02 21:08 · claude · created in Todo
