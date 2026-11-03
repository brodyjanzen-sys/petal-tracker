---
id: PTL-17
title: "More techniques: turbot fish, empty rectangle, finned X-Wing, unique rectangles 2–4"
status: Todo
priority: high
project: engine
milestone: M1 First Bloom
labels: [engine, parity]
assignee: puzzle-engineer
estimate: 5
parent: null
blocked_by: [PTL-6]
branch: null
created: 2026-11-02
updated: 2026-11-02
---

## User story

As Player One, I want hints that always have a clear logical next step on hard puzzles, so I'm never told to guess.

## Acceptance criteria

- [ ] Turbot Fish, Empty Rectangle, Finned/Sashimi X-Wing, Unique Rectangle types 2–4 implemented as step data
- [ ] Each technique has a tier and weight in the grader
- [ ] Soundness property test still passes across many generated puzzles
- [ ] Golden positions added for each

## QA test points

- `swift-test.sh SudokuEngine` incl. soundness + golden suites — show output.
- Tier distribution re-measured with `sudoku-tool` (release) and recorded in the README.
- Parity: TQ-17, TQ-18, TQ-30, TQ-33
- Vibe: relaxing

## Plan

_Plan via /ticket-plan._

## Activity

- 2026-11-02 19:52 · claude · created in Todo
