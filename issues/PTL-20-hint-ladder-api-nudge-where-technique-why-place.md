---
id: PTL-20
title: "Hint ladder API: nudge → where → technique → why → place"
status: Todo
priority: high
project: engine
milestone: M1 First Bloom
labels: [engine, parity, differentiator]
assignee: puzzle-engineer
estimate: 3
parent: null
blocked_by: [PTL-6, PTL-19]
branch: null
created: 2026-11-02
updated: 2026-11-02
---

## User story

As Player One, I want hints that start as a gentle nudge and only get specific if I ask again, reading the notes I've already made, so I learn instead of being handed answers.

## Acceptance criteria

- [ ] Given board + her notes, returns a ladder: region nudge, focus cells, technique, explanation data (units, links, eliminations), the placement
- [ ] Mistakes first: wrong digits or wrongly removed candidates come before any technique
- [ ] Step selection prefers the easiest step, then the one nearest her last interaction
- [ ] Explanation template id per technique (≤2 short sentences + highlight map) — data only, UI localizes

## QA test points

- Tests: a wrong digit is pointed out before any technique; ladder levels are consistent with each other; notes-aware selection picks the step her notes set up.
- Parity: AH-01, AH-02, AH-03, AH-04, HE-01, HE-02, HE-03, HE-05
- Vibe: relaxing · fun (aha moments)

## Plan

_Plan via /ticket-plan._

## Activity

- 2026-11-02 19:52 · claude · created in Todo
