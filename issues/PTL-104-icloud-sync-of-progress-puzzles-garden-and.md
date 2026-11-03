---
id: PTL-104
title: "iCloud sync of progress, puzzles, garden & settings"
status: Backlog
priority: medium
project: platform
milestone: M2 The Gift
labels: [infra, human]
assignee: ios-engineer
estimate: 5
parent: null
blocked_by: [PTL-55, PTL-112]
branch: null
created: 2026-11-02
updated: 2026-11-02
---

## User story

As Player One, I want my garden and puzzles on all my devices.

## Acceptance criteria

- [ ] CloudKit-backed SwiftData; conflict policy never drops progress
- [ ] Works offline; syncs later
- [ ] Needs the Apple Developer Program

## QA test points

- Two-simulator sync test; conflict test.
- Parity: PL-02, PD-12
- Vibe: relaxing

## Plan

_Plan via /ticket-plan._

## Activity

- 2026-11-02 19:52 · claude · created in Backlog
- 2026-11-02 19:52 · claude · blocked_by: +PTL-112
