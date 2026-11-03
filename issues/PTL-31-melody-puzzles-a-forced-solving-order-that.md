---
id: PTL-31
title: "Melody puzzles: a forced solving order that plays a tune"
status: Backlog
priority: low
project: engine
milestone: M3 Wonder
labels: [engine, secret]
assignee: puzzle-engineer
estimate: 8
parent: null
blocked_by: [PTL-6]
branch: null
created: 2026-11-02
updated: 2026-11-02
---

## User story

As Brody, I want to craft a puzzle whose natural solving order plays a chosen melody, so a song can be hidden inside a sudoku.

## Acceptance criteria

- [ ] Given a note sequence, search for a puzzle whose singles-only order places digits matching that sequence (with tolerance)
- [ ] Offline tool in `sudoku-tool`; output is a normal puzzle
- [ ] Melody stored by key only — never the song content in the repo

## QA test points

- Tool run on a sample melody produces a unique puzzle whose forced order matches; test included.
- Vibe: fun · girly

## Plan

_Plan via /ticket-plan._

## Activity

- 2026-11-02 19:52 · claude · created in Backlog
