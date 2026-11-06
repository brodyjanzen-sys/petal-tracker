---
id: PTL-198
title: "Decide the Road's order of places 5 and 7 (code vs world bible)"
status: Backlog
priority: low
project: world
milestone: null
labels: [design]
assignee: game-designer
estimate: 1
parent: null
blocked_by: []
branch: null
created: 2026-11-06
updated: 2026-11-06
---

## User story

As Brody, I want the order of the places on the Road to be decided once, so the app, the world bible and the native app all agree before places 5–7 are ever drawn.

## Acceptance criteria

- [ ] Brody picks the order of places 5 and 7: the code's `ROAD_PLACES` (web/src/puzzles.ts) and `docs/game-design/progression.md` have 5 Lantern Bridge · 6 Moon Pool · 7 Sea Glass Shore; `docs/game-design/world-bible.md` §3 has 5 Sea Glass Shore · 6 Moon Pool · 7 Lantern Bridge
- [ ] The code, progression.md and the world bible agree; place ids never change (postcards keep their place by id)

## QA test points

- keepsakes/postcard tests still pass; no saved postcard changes its place

Found by the PTL-181 and PTL-182 planners (2026-11-06). Nothing she can see depends on it until chapter 5.

## Plan

_No plan yet._

## Activity

- 2026-11-06 08:00 · claude · created in Backlog
