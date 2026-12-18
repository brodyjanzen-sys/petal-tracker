---
id: PTL-167
title: "Review the kickoff code (tk, SudokuEngine) — merged before review"
status: Todo
priority: high
project: foundations
milestone: M1 First Bloom
labels: [infra]
assignee: qa-playtester
estimate: 3
parent: null
blocked_by: [PTL-7]
branch: null
created: 2026-11-02
updated: 2026-12-18
---

## User story

As Brody, I want the code that landed at kickoff reviewed properly, because it was merged on my say-so before the usual /code-review pass ran.

## Acceptance criteria

- [ ] `/code-review` run once over `tools/tk` and `Packages/SudokuEngine`, and `/security-review` over `tk serve`'s local HTTP endpoints. The finished web app is out of scope (decided 2026-12-18: any fix there would mean a release to her phone)
- [ ] Every finding fixed on a ticket branch, or consciously scoped out into a new ticket
- [ ] Findings summary recorded on this ticket

## QA test points

- After fixes: `bash scripts/qa.sh` green (it runs `swift-test.sh` and `bun test tools/tk`).
- Vibe: chill — no surprises later

## Plan

_No plan yet._

## Activity

- 2026-11-02 21:08 · claude · created in Todo
- 2026-12-18 16:48 · claude · milestone: M0 Seedling → M1 First Bloom
- 2026-12-18 16:48 · claude · blocked_by: +PTL-7
- 2026-12-18 16:48 · claude · title: "Review the kickoff code (tk, SudokuEngine, web) — merged before review" → "Review the kickoff code (tk, SudokuEngine) — merged before review"
