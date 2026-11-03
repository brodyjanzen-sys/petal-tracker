---
id: PTL-23
title: "Daily seed scheme: the same puzzle for a date on every device"
status: Todo
priority: high
project: engine
milestone: M1 First Bloom
labels: [engine]
assignee: puzzle-engineer
estimate: 2
parent: null
blocked_by: [PTL-6]
branch: null
created: 2026-11-02
updated: 2026-11-02
---

## User story

As Player One, I want today's bloom to be the same puzzle on my phone and iPad, and still be there if I play it next week.

## Acceptance criteria

- [ ] Date (local calendar day) → seed, with a version number in the scheme
- [ ] Weekly tier rhythm encoded (gentler early week, a little spicier on Saturday)
- [ ] Reproducibility tests with fixed expected puzzles for sample dates

## QA test points

- Golden test: the puzzles for three fixed dates never change across runs or builds.
- Parity: DE-01, DE-02
- Vibe: chill

## Plan

_Plan via /ticket-plan._

## Activity

- 2026-11-02 19:52 · claude · created in Todo
