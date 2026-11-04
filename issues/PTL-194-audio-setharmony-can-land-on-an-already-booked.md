---
id: PTL-194
title: "Audio: setHarmony() can land on an already-booked downbeat (new board, leaving the Rush)"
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

As Player One, I want a new board or the end of a Rush to change harmony without a chord clash, so the music never sounds out of key.

## Acceptance criteria

- [ ] setHarmony() picks the first unbooked downbeat (the shared free-bar logic PTL-179 added for solved()/finale())
- [ ] No old-chord pad/bass note sounds under the new harmony's first bar

## QA test points

- Unit with the fake audio clock: harmony change near a bar boundary lands on a free bar. Found while fixing PTL-179's review.
- Vibe: relaxing — never out of key

## Plan

_No plan yet._

## Activity

- 2026-11-04 12:25 · claude · created in Backlog
