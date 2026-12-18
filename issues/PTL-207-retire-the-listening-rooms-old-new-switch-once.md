---
id: PTL-207
title: "Retire the listening room's old/new switch once Brody's instrument picks are final"
status: Canceled
priority: low
project: web
milestone: null
labels: [audio, infra]
assignee: sound-designer
estimate: 1
parent: null
blocked_by: []
branch: null
created: 2026-11-14
updated: 2026-12-18
---

## User story

_As a …, I want …, so that …_

## Acceptance criteria

- [ ] …

## QA test points

- …

## Plan

_No plan yet._

## Activity

- 2026-11-14 12:28 · claude · created in Backlog
- 2026-11-14 12:28 · claude · comment: From the web M2 milestone /code-review (finding 7): the ?listen old/new comparison runs through production engine paths as `if (this.vintage)` branches (kick, roll, rain-groove snare, beatTone, space, buildTape, VERB_OUT). Once Brody's picks are final, either remove the vintage path or express it as track data (e.g. rush.kit set by vintageOf()). Vibe: none directly — keeps her build lean.
- 2026-12-18 14:23 · claude · comment: Canceled by Brody 2026-12-18: the music doesn't sound good enough to ship. The code is kept as git tag archive/web-m2-avril-and-xtal; music is revisited in the native app (project sound).
- 2026-12-18 14:23 · brody · status: Backlog → Canceled
