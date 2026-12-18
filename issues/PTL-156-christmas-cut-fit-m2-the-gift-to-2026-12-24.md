---
id: PTL-156
title: "Christmas cut: fit M2 The Gift to 2026-12-24"
status: Canceled
priority: high
project: ship
milestone: M2 The Gift
labels: [human, docs]
assignee: game-designer
estimate: 2
parent: null
blocked_by: []
branch: null
created: 2026-11-02
updated: 2026-12-18
---

## User story

As Brody, I want the native "M2 The Gift" scope trimmed to what can be polished by Christmas 2026, so she gets something lovely and finished rather than something big and rough.

## Acceptance criteria

- [ ] Every M1 + M2 ticket reviewed against ~7 weeks of build time (Xcode not yet installed on 2026-11-02)
- [ ] A "Christmas cut" list: must-have for the gift vs moved to M3 Wonder — with the reason for each move
- [ ] The cut keeps the signature moments: breathing board, play-is-music, the bloom, petals, the daily garden, at least one secret
- [ ] Tickets moved with `tk set … milestone=…`; Brody approves the cut

## QA test points

- `scripts/tk ls --milestone "M2 The Gift"` total estimate fits the remaining weeks with buffer for playtesting.
- Vibe: chill — no crunch; finished beats big.

## Plan

_No plan yet._

## Activity

- 2026-11-02 19:58 · claude · created in Todo
- 2026-12-18 14:23 · claude · comment: Canceled by Brody 2026-12-18: there's no Christmas deadline. The native app ships when it's ready, project by project.
- 2026-12-18 14:23 · brody · status: Todo → Canceled
- 2026-12-18 14:28 · brody · milestone: M2 The Gift → none
- 2026-12-18 14:28 · claude · milestone: none → M2 The Gift
