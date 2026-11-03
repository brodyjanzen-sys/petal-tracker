---
id: PTL-69
title: "Exact save & resume — every move, every relaunch"
status: Todo
priority: urgent
project: board
milestone: M1 First Bloom
labels: [infra]
assignee: ios-engineer
estimate: 3
parent: null
blocked_by: [PTL-55, PTL-57]
branch: null
created: 2026-11-02
updated: 2026-11-02
---

## User story

As Player One, I want to close the app mid-puzzle and come back to exactly where I was — selection, notes, everything.

## Acceptance criteria

- [ ] Every move persisted (debounced) + on background
- [ ] Multiple in-progress puzzles (daily, journey, quiet play) kept separately
- [ ] Restore includes selection, notes, colours, undo history

## QA test points

- UI test: play → terminate → relaunch → identical state (screenshot diff).
- Parity: BI-13
- Vibe: relaxing

## Plan

_Plan via /ticket-plan._

## Activity

- 2026-11-02 19:52 · claude · created in Todo
