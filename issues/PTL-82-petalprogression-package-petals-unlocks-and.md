---
id: PTL-82
title: "PetalProgression package: petals, unlocks & journey state"
status: Todo
priority: high
project: progression
milestone: M1 First Bloom
labels: [feature]
assignee: game-designer
estimate: 5
parent: null
blocked_by: []
branch: null
created: 2026-11-02
updated: 2026-11-02
---

## User story

As the team, we want the whole reward system as pure, tested Swift, so petals and unlocks can never be lost or double-granted.

## Acceptance criteria

- [ ] `Packages/PetalProgression`: petals ledger (append-only), unlock graph, journey state, collections, secrets ledger types
- [ ] Rewards per `docs/game-design/progression.md`; no penalties anywhere
- [ ] Idempotent grants keyed by puzzle id

## QA test points

- `swift-test.sh PetalProgression` passes — show output (incl. double-grant and replay tests).
- Vibe: fun

## Plan

_Plan via /ticket-plan._

## Activity

- 2026-11-02 19:52 · claude · created in Todo
- 2026-11-02 20:03 · claude · comment: Petals are now XP (never spent) driving Bloom levels — see progression.md and PTL-165.
