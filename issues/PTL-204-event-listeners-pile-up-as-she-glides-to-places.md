---
id: PTL-204
title: "Event listeners pile up as she glides to places on the Isle"
status: Backlog
priority: low
project: web
milestone: null
labels: [perf, bug]
assignee: ios-engineer
estimate: 1
parent: null
blocked_by: []
branch: null
created: 2026-11-12
updated: 2026-11-12
---

## User story

As Player One, I want Petal to stay light on my iPhone however long I play, so it never slows down or restarts.

## What we saw
Found while soaking PTL-182 (2026-11-12): WebKit soak variant **G** (gliding to places on the Home Isle: the Garden, sheets) grows the page's event-listener count from 78 to 285 over a run, while D stays flat. The Sky Chart (variant K) stays flat; this predates it. PTL-195's arrival also adds +1 listener per arrival (the line's bubble; seen on variants M and ML).

## Acceptance criteria

- [ ] Soak G's listener count levels off (returns near its start after each glide), with the cause fixed at its source.
- [ ] The arrival's +1 listener per run is gone (variants M / ML flat).
- [ ] No change to how anything looks, sounds or moves.

## QA test points

- Soak G, M, ML before and after; listeners, element count, memory side by side.

## Plan

_No plan yet._

## Activity

- 2026-11-12 22:16 · claude · created in Backlog
