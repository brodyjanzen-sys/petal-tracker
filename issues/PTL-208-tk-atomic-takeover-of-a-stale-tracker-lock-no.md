---
id: PTL-208
title: "tk: atomic takeover of a stale tracker lock (no duplicate ids)"
status: Backlog
priority: low
project: foundations
milestone: null
labels: [infra]
assignee: ios-engineer
estimate: 1
parent: null
blocked_by: []
branch: null
created: 2026-12-18
updated: 2026-12-18
---

## User story

As Brody, I want two agents using `tk` at the same moment to never create two tickets with the same number, even right after a `tk` process crashed.

## Acceptance criteria

- [ ] Taking over a stale `.tk.lock` (its process is gone, or it is older than a minute) is atomic: only one waiter can win, and a waiter can never delete a lock another waiter just took
- [ ] A test reproduces the race deterministically (e.g. an injected pause between reading the stale pid and removing the file) and fails before the fix
- [ ] `bun test tools/tk` and `tk validate` stay green

## QA test points

- Kill a `tk` mid-write so `.tk.lock` is left behind, then run two `tk new` at once: two different ids.
- Vibe: chill, the tracker never surprises anyone

## Plan

_No plan yet._

## Activity

- 2026-12-18 23:20 · claude · created in Backlog
