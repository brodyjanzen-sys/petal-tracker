---
id: PTL-209
title: "tk board: keep secret tickets out of the page source and /api/data"
status: Todo
priority: medium
project: foundations
milestone: null
labels: [infra]
assignee: ios-engineer
estimate: 2
parent: null
blocked_by: []
branch: null
created: 2026-12-18
updated: 2026-12-18
---

## User story

As Brody, I want `secret` tickets to stay out of the board's page source and `/api/data` unless I ask for spoilers, so Player One can't read her surprises from a board left open on the Mac.

## Acceptance criteria

- [ ] `tk html` and `tk serve` leave out the title, sections and activity of `secret` issues by default (an id-only stub keeps blocker links and counts working)
- [ ] An explicit opt-in (e.g. `tk html --spoilers`, `tk serve --spoilers`) includes them, as today's on-screen toggle does
- [ ] The ADR 0002 note that "the spoiler toggle is a courtesy, not security" is updated to match
- [ ] A test shows a secret issue's text absent from the default page and from `/api/data`

## QA test points

- Open the board, View Source, search for a secret ticket's title: not there. With `--spoilers`: there.
- Vibe: girly, the surprises stay surprises

## Plan

_No plan yet._

## Activity

- 2026-12-18 23:20 · claude · created in Backlog
- 2026-12-18 23:27 · claude · status: Backlog → Todo
- 2026-12-18 23:27 · brody · comment: Brody 2026-12-18: yes, schedule it, before real surprises go into the secrets project. PTL-126 (secrets framework) now waits on it.
