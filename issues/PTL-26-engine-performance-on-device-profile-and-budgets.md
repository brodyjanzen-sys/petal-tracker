---
id: PTL-26
title: "Engine performance on device: profile & budgets"
status: Todo
priority: medium
project: engine
milestone: M1 First Bloom
labels: [perf]
assignee: puzzle-engineer
estimate: 2
parent: null
blocked_by: [PTL-8, PTL-6]
branch: null
created: 2026-11-02
updated: 2026-11-02
---

## User story

As Player One, I want puzzles and hints to appear instantly and the phone to stay cool.

## Acceptance criteria

- [ ] Measured on a real iPhone: generate Bud/Bloom ≤100 ms, hint ≤50 ms (≤150 ms with chains)
- [ ] Budgets recorded in `docs/architecture.md`; regressions caught by a perf test
- [ ] Generation runs off the main actor

## QA test points

- Device timings recorded on this ticket (release build).
- Vibe: chill

## Plan

_Plan via /ticket-plan._

## Activity

- 2026-11-02 19:52 · claude · created in Todo
