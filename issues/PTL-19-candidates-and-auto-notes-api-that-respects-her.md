---
id: PTL-19
title: "Candidates & auto-notes API that respects her own notes"
status: Todo
priority: high
project: engine
milestone: M1 First Bloom
labels: [engine, parity]
assignee: puzzle-engineer
estimate: 2
parent: null
blocked_by: [PTL-5]
branch: null
created: 2026-11-02
updated: 2026-11-02
---

## User story

As Player One, I want auto-notes, auto-cleanup and legal-only notes that work with the notes I wrote by hand, so the board helps without taking over.

## Acceptance criteria

- [ ] API to compute full candidates, fill a selection, and clean peers after a placement
- [ ] Distinguishes hand-written vs auto notes; never silently overwrites hers
- [ ] Legal-only check flags a note that conflicts with a placed digit
- [ ] Contradiction detection: reports when the board can't be finished from here

## QA test points

- Unit tests for every toggle combination (auto-notes on/off × cleanup on/off × legal-only on/off).
- Contradiction case covered.
- Parity: NO-05, NO-06, NO-07, NO-10, AH-07
- Vibe: chill

## Plan

_Plan via /ticket-plan._

## Activity

- 2026-11-02 19:52 · claude · created in Todo
