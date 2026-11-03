---
id: PTL-24
title: "Never-repeat ledger: no puzzle ever comes back twice"
status: Todo
priority: medium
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

As Player One, I never want to recognise a puzzle I've already solved.

## Acceptance criteria

- [ ] Canonical puzzle hash (invariant to digit relabelling/symmetry where cheap)
- [ ] Ledger API the app persists; generator and bank skip seen hashes
- [ ] Ledger survives app updates (and syncs with iCloud later)

## QA test points

- Unit tests: relabelled/rotated duplicates hash equal; generator skips a seen hash.
- Parity: PD-12
- Vibe: fun

## Plan

_Plan via /ticket-plan._

## Activity

- 2026-11-02 19:52 · claude · created in Todo
