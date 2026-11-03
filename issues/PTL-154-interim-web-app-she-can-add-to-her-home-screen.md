---
id: PTL-154
title: "Interim web app she can add to her home screen"
status: In Progress
priority: urgent
project: web
milestone: M0 Seedling
labels: [feature, playtest, ui, audio]
assignee: ios-engineer
estimate: 8
parent: null
blocked_by: []
branch: null
created: 2026-11-02
updated: 2026-11-02
---

## User story

As Player One, I want to tap a Petal icon on my home screen and play a calm, beautiful sudoku right away — with music, notes, hints, a daily bloom and my progress saved — while the full iPhone app is still being made.

## Acceptance criteria

- [ ] Installable PWA: manifest, icons (incl. apple-touch-icon), standalone display, iOS safe areas, offline via service worker, no browser chrome when launched from the home screen
- [ ] Board from the feel prototype + v0 design system: breathing slab, highlights, notes (corner + centre), auto-cleanup, optional auto-notes, undo/redo, erase, gentle mistake styles (Gentle / Teacher / Purist)
- [ ] Puzzles: a graded bank across tiers (Gentle → Expert), every puzzle uniqueness-checked; Quiet Play by tier; Today's Bloom (date-seeded, same for everyone); never repeats
- [ ] Hints: mistake-first, then nudge → technique pattern → answer, from a real logical solver (no guessing)
- [ ] Play is music: digit notes, house arpeggios, adaptive layers, bloom cadence; sound toggle; works with the ringer on, with a clear option for silent mode
- [ ] Progress persists on her phone (in-progress puzzle, petals, a simple daily garden), survives closing the app; export/import backup
- [ ] Calm Contract holds: no timer shown by default, no failure states, minimal text; Reduce Motion respected

## QA test points

- Headless/Chrome checks at 375 × 812 and 430 × 932: no console errors; place digits; complete a row (ripple + arpeggio fires); solve a puzzle end-to-end (bloom); reload mid-puzzle → resumes exactly.
- `bun test` for the JS solver/grader/generator: uniqueness, soundness (hint steps never contradict the solution), tier sanity, date-seed determinism.
- Lighthouse-style PWA checks: manifest valid, service worker registered, works offline after first load.
- Device playtest on her iPhone via Add to Home Screen (PTL-156).
- Vibe: girly · chill · relaxing · fun

## Plan

_No plan yet._

## Activity

- 2026-11-02 19:55 · claude · created in In Progress
