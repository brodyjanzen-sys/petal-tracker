---
id: PTL-190
title: "Rush without the streak; mistakes you can actually see"
status: Done
priority: urgent
project: web
milestone: M0 Seedling
labels: [ui, ux, motion, playtest]
assignee: art-director
estimate: 2
parent: null
blocked_by: []
branch: fix/ptl-190-rush-streak-errors
created: 2026-11-02
updated: 2026-11-13
---

## User story

As Player One, I want the Rush to feel exciting without anything streaking across the numbers I'm reading — and I want to actually notice when I've put a wrong number in.

## Acceptance criteria

- [x] No sweep/streak ever crosses the board's cells; Rush beat energy lives in the rim, aura and world instead
- [x] A wrong number (Gentle mode) is clearly noticeable: the digit turns a strong rose, a rose ring stays on the cell until fixed, a clearer wobble + the soft sigh
- [x] The digit it clashes with (row/column/box) gets a matching rose outline so she sees why (Gentle + Teacher)
- [x] Still calm: no harsh red, no buzzer, contrast ≥ 4.5:1 in Dawn and Moonlight; Reduce Motion → no wobble

## QA test points

- Chrome screenshots: Rush stage 2 (no streak over cells), a wrong digit + its clashing peer in both themes.
- Brody/Player One on device: "would you notice this mistake at a glance?"
- Vibe: relaxing · fun

## Plan

_No plan yet._

## Activity

- 2026-11-02 23:37 · claude · created in In Progress
- 2026-11-02 23:37 · claude · comment: Brody (2026-11-02): 'the white streak across the board is too distracting on rush, and errors are not noticeable enough'.
- 2026-11-02 23:37 · claude · branch: none → fix/ptl-190-rush-streak-errors
- 2026-11-02 23:40 · claude · comment: Done on fix/ptl-190-rush-streak-errors @ 25f8d2b: sweep removed (aura beat instead), rose digit + ring + clash outline + clearer wobble. Verified in Chrome (Moonlight): wrong 3 + clashing given 3 outlined; Rush stage 2 with no streak; no console errors. 100/100 tests. On the test link; to ship with the WebKit soak fix as v0.2.2.
- 2026-11-03 07:57 · claude · comment: Released in web v0.2.2 (Brody: 'release when done', 2026-11-03): main 7b91b8e, tag v0.2.2, live on her link + test link; second open verified, no console errors. Gate: tracker valid, tk 13/13, web 127/127, typecheck clean, engine ✓.
- 2026-11-03 07:57 · claude · status: In Progress → QA
- 2026-11-13 22:28 · brody · comment: Brody (2026-11-13, chat): 'all good' — the Rush without the streak and the clearer mistakes feel right on her phone.
- 2026-11-13 22:28 · claude · status: QA → Done
