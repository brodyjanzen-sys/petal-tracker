---
id: PTL-25
title: "Difficulty fingerprint & tier names (Seedling → Evergreen)"
status: Todo
priority: medium
project: engine
milestone: M1 First Bloom
labels: [engine, ux]
assignee: puzzle-engineer
estimate: 2
parent: null
blocked_by: [PTL-6]
branch: null
created: 2026-11-02
updated: 2026-11-02
---

## User story

As Player One, I want difficulty that feels honest and has pretty names, and — if I'm curious — to know what technique a puzzle needs.

## Acceptance criteria

- [ ] Six tiers named Seedling, Sprout, Bud, Bloom, Blossom, Evergreen mapped to engine tiers
- [ ] Fingerprint: max tier + counts of hardest steps (e.g. 'T5: 2× XY-Wing')
- [ ] Opt-in pre-solve reveal data for the UI

## QA test points

- Tests that tier mapping is total and fingerprints are stable for golden puzzles.
- Parity: PD-03, PD-04, HE-04
- Vibe: girly

## Plan

_Plan via /ticket-plan._

## Activity

- 2026-11-02 19:52 · claude · created in Todo
