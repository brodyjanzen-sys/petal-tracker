---
id: PTL-27
title: "Picture puzzles: givens shaped like a heart, flower, star, moon or initial"
status: Backlog
priority: medium
project: engine
milestone: M2 The Gift
labels: [engine, delight, differentiator]
assignee: puzzle-engineer
estimate: 5
parent: null
blocked_by: [PTL-6]
branch: null
created: 2026-11-02
updated: 2026-11-02
---

## User story

As Player One, I want some puzzles whose starting digits draw a little picture, so a puzzle can be a gift in itself.

## Acceptance criteria

- [ ] Generator accepts a 9×9 mask; givens appear only inside it, unique solution preserved
- [ ] Masks for heart, flower, star, crescent moon and a few letters
- [ ] Grading still applies; masks that can't hit a tier fall back gracefully

## QA test points

- Tests: every generated picture puzzle is unique and its givens ⊆ mask.
- Parity: PD-07
- Vibe: girly · fun

## Plan

_Plan via /ticket-plan._

## Activity

- 2026-11-02 19:52 · claude · created in Backlog
