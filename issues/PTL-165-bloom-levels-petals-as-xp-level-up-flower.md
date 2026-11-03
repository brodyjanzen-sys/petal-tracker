---
id: PTL-165
title: "Bloom levels: petals as XP, level-up flower"
status: Todo
priority: urgent
project: progression
milestone: M1 First Bloom
labels: [feature, delight]
assignee: game-designer
estimate: 3
parent: null
blocked_by: [PTL-82]
branch: null
created: 2026-11-02
updated: 2026-11-02
---

## User story

As Player One, I want my petals to add up to Bloom levels, each one opening a flower and a little gift, so every puzzle moves me forward.

## Acceptance criteria

- [ ] Petals = XP, never spent or lost; per-solve amounts and bonuses per progression.md
- [ ] Level curve `20 + 6·(L−1)`; tested pure function; progress persists
- [ ] Corner flower fills petal by petal toward the next Bloom; level number small
- [ ] Level-up moment: the flower opens, motif + music-box haptic, then the gift ceremony (PTL-84)
- [ ] Multiple level-ups at once queue gracefully

## QA test points

- Unit tests: curve, awarding, no double-grant on replay/restore.
- Screenshot: the corner flower at 0%, 50%, level-up.
- Vibe: fun · girly

## Plan

_No plan yet._

## Activity

- 2026-11-02 20:03 · claude · created in Todo
- 2026-11-02 20:03 · claude · blocked_by: +PTL-82
