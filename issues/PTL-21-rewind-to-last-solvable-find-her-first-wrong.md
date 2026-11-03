---
id: PTL-21
title: "Rewind to last solvable: find her first wrong placement"
status: Todo
priority: medium
project: engine
milestone: M1 First Bloom
labels: [engine, differentiator]
assignee: puzzle-engineer
estimate: 2
parent: null
blocked_by: [PTL-5]
branch: null
created: 2026-11-02
updated: 2026-11-02
---

## User story

As Player One, when I'm tangled, I want one tap to take me back to the last moment the board was still solvable, so a mistake never ruins a puzzle.

## Acceptance criteria

- [ ] Given the move history, returns the index of the last state consistent with the solution
- [ ] Handles digits and notes; never loses her other progress beyond that point without saying so (via UI)
- [ ] Fast (≤20 ms for 200 moves)

## QA test points

- Unit tests over scripted move histories with mistakes at various points.
- Parity: BI-07
- Vibe: relaxing

## Plan

_Plan via /ticket-plan._

## Activity

- 2026-11-02 19:52 · claude · created in Todo
