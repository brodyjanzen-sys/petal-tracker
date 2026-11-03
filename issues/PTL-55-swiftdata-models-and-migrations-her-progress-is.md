---
id: PTL-55
title: "SwiftData models & migrations — her progress is irreplaceable"
status: Todo
priority: urgent
project: platform
milestone: M1 First Bloom
labels: [infra]
assignee: ios-engineer
estimate: 3
parent: null
blocked_by: [PTL-8]
branch: null
created: 2026-11-02
updated: 2026-11-02
---

## User story

As Player One, I never want to lose a puzzle, a petal or a flower — not after a crash, an update, or a year.

## Acceptance criteria

- [ ] Models for in-progress puzzles (givens, entries, notes, colours, history), solved history, petals, unlocks, journey, album, daily calendar, settings, secrets ledger
- [ ] Additive migration plan + a migration test fixture
- [ ] Save debounced on every move and on backgrounding

## QA test points

- Tests: create → kill → relaunch restores exactly; migration fixture opens under the new schema.
- Parity: BI-13
- Vibe: relaxing

## Plan

_Plan via /ticket-plan._

## Activity

- 2026-11-02 19:52 · claude · created in Todo
