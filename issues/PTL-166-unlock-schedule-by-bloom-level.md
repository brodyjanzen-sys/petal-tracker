---
id: PTL-166
title: "Unlock schedule by Bloom level"
status: Backlog
priority: high
project: progression
milestone: M2 The Gift
labels: [feature]
assignee: game-designer
estimate: 2
parent: null
blocked_by: [PTL-165]
branch: null
created: 2026-11-02
updated: 2026-11-02
---

## User story

As Player One, I want a gift at every Bloom level, with the big ones — new music and themes — spaced so there's always something lovely coming.

## Acceptance criteria

- [ ] Unlock schedule from progression.md encoded as data (Bloom → gift)
- [ ] Every level grants at least a small gift; tracks at 1/3/5/7/10/13/16/20
- [ ] Unlocks are idempotent and survive reinstall-from-backup

## QA test points

- Unit tests over the schedule; dev switch to grant levels and see each gift.
- Vibe: fun

## Plan

_No plan yet._

## Activity

- 2026-11-02 20:03 · claude · created in Backlog
- 2026-11-02 20:03 · claude · blocked_by: +PTL-165
