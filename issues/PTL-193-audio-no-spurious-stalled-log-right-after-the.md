---
id: PTL-193
title: "Audio: no spurious 'stalled' log right after the context resumes from suspended"
status: Backlog
priority: low
project: sound
milestone: null
labels: [audio, bug]
assignee: null
estimate: null
parent: null
blocked_by: []
branch: null
created: 2026-11-04
updated: 2026-11-04
---

## User story

As Brody reading App health, I want "audio clock stalled" to mean a real stall, not the first moment after Petal wakes from the background.

## Acceptance criteria

- [ ] After the AudioContext resumes from suspended, the stall watch resets its baseline, so no spurious "stalled" entry is logged
- [ ] A real stall is still detected and logged once

## QA test points

- Unit: ClockWatch resume → no stall; frozen clock → one stall. Found while fixing PTL-179's review (pre-existing behaviour).
- Vibe: chill

## Plan

_No plan yet._

## Activity

- 2026-11-04 12:25 · claude · created in Backlog
