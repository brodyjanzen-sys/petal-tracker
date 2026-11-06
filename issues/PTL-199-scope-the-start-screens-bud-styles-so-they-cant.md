---
id: PTL-199
title: "Scope the start screen's bud styles so they can't leak onto other flowers"
status: Backlog
priority: low
project: web
milestone: null
labels: [ui, bug]
assignee: ios-engineer
estimate: 1
parent: null
blocked_by: []
branch: null
created: 2026-11-06
updated: 2026-11-06
---

## User story

As Player One, I want today's flower to look the same everywhere, without a stray pink disc or a second breathing loop leaking in from the start screen's styles.

## Acceptance criteria

- [ ] The intro's `.bud` rule is scoped to the intro (e.g. `.intro .bud`) so it can't paint on other buds
- [ ] Check whether it was also painting on the puzzle board's daily seal; fix if so
- [ ] No visual change anywhere except removing the leak

## QA test points

- Screenshots: the start screen bud, Home's day flower, the board's daily seal — before/after

Found by PTL-197's builder (fixed for `#home` only on that ticket, by design).

## Plan

_No plan yet._

## Activity

- 2026-11-06 08:00 · claude · created in Backlog
