---
id: PTL-105
title: "Performance & battery: 120 Hz, idle render loop, audio suspend"
status: Backlog
priority: medium
project: platform
milestone: M2 The Gift
labels: [perf]
assignee: ios-engineer
estimate: 3
parent: null
blocked_by: [PTL-76]
branch: null
created: 2026-11-02
updated: 2026-11-02
---

## User story

As Player One, I want Petal smooth and my phone cool, even during long sessions.

## Acceptance criteria

- [ ] No dropped frames in bloom/ripples on ProMotion
- [ ] Render loop idles when the board is static
- [ ] Cold launch ≤1.5 s

## QA test points

- Instruments traces recorded on device.
- Parity: PL-14
- Vibe: chill

## Plan

_Plan via /ticket-plan._

## Activity

- 2026-11-02 19:52 · claude · created in Backlog
