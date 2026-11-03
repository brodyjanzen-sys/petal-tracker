---
id: PTL-174
title: "Number pad: fill & emphasis instead of count dots"
status: In Progress
priority: high
project: web
milestone: M0 Seedling
labels: [ui, ux, playtest]
assignee: ios-engineer
estimate: 2
parent: null
blocked_by: []
branch: null
created: 2026-11-02
updated: 2026-11-02
---

## User story

As Player One, I want to feel at a glance which numbers are nearly finished, without counting dots.

## Acceptance criteria

- [ ] Count dots removed from the number pebbles
- [ ] A soft colour fill rises in each pebble with placed/9, springing as digits are placed/erased
- [ ] 1–2 left: bolder numeral + gentle glow that breathes with the music; completed: the little flower
- [ ] Contrast ≥ 4.5:1 over the fill in Dawn and Moonlight; Reduce Motion → static glow; screen readers still hear the real count

## QA test points

- Chrome screenshots: pad at a mixed state (empty / half / 8 of 9 / done) in both themes.
- Brody on Android: "can I tell which numbers are almost done without thinking?"
- Vibe: girly · relaxing — feel, don't count

## Plan

_No plan yet._

## Activity

- 2026-11-02 21:45 · claude · created in In Progress
- 2026-11-02 21:45 · claude · comment: Brody (2026-11-02): 'instead of the literal count on each number, use an intuitive UX like bolder emphasis, etc.' Folded into the PTL-169 builder's batch (same code).
