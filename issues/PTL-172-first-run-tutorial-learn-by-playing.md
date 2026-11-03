---
id: PTL-172
title: "First-run tutorial: learn by playing"
status: Done
priority: urgent
project: web
milestone: M0 Seedling
labels: [ux, feature, playtest]
assignee: game-designer
estimate: 5
parent: null
blocked_by: [PTL-171, PTL-169, PTL-170]
branch: feat/ptl-171-tutorial-profile
created: 2026-11-02
updated: 2026-11-02
---

## User story

As Player One, I want a friendly first-time walkthrough that teaches me sudoku and how Petal works by actually playing, so I'm never confused.

## Acceptance criteria

- [ ] Flow per docs/game-design/tutorial.md §2: hello (name + picture) → sudoku? → rule → first note → sing → pencil → oops → firefly → bloom, then the home tour
- [ ] Learn-by-doing on a real 4×4 board; every step skippable; "I know sudoku" skips the rules
- [ ] Runs once on first launch; replayable from Settings
- [ ] Calm Contract: no pressure, kind copy, Reduce Motion paths

## QA test points

- Chrome: full run-through at phone size, screenshot every step; skip paths; replay from Settings; no console errors.
- Device playtest: Brody runs it cold; then Player One.
- Vibe: chill · fun — she should feel clever, never lost

## Plan

_No plan yet._

## Activity

- 2026-11-02 21:41 · claude · created in Todo
- 2026-11-02 21:41 · claude · blocked_by: +PTL-171 +PTL-169 +PTL-170
- 2026-11-02 21:41 · claude · comment: Brody (2026-11-02): "She's going to need a full tutorial, she'll have a lot of questions about how it works. also can you let her have an account with a name and profile pic?" Spec: docs/game-design/tutorial.md.
- 2026-11-02 22:25 · claude · status: Todo → In Progress
- 2026-11-02 22:25 · claude · branch: none → feat/ptl-171-tutorial-profile
- 2026-11-02 22:25 · claude · comment: Brody (2026-11-02): 'start the tutorial and profile now'. Built in a separate worktree on feat/ptl-171-tutorial-profile (from dd3e92e) because the Rush (PTL-185) is concurrently editing web/ in the main checkout.
- 2026-11-02 22:48 · game-designer · comment: Built on feat/ptl-171-tutorial-profile. 4×4 learn-by-doing tutorial spoken by Petal (the firefly): hello → played before? → rule → first note → a row sings → pencil → mistake + eraser → firefly (where / why / answer) → finish & bloom → 7-stop spotlight tour → end card. Every step skippable (skip ›, ×), 'I know sudoku' path, replay from the guide. Verified end to end in Chrome from a fresh state; no console errors. Reduce Motion not checked on a device.
- 2026-11-02 22:51 · claude · comment: Combined on feat/web-batch-2 @ e5d7a3b (Rush + Android fit + tutorial/profile/guide; clean merge). Lead check: 71/71 tests, typecheck clean, build ok; phone-frame 290×640: document = viewport, tutorial hello renders. On the test link https://preview.petal-bloom-1g8.pages.dev. Her link untouched.
- 2026-11-02 22:55 · claude · comment: Released in web v0.2.0 (Brody: 'release', 2026-11-02): staging a4b5944 → main 5108eee, tag v0.2.0, live at https://petal-bloom-1g8.pages.dev (verified: update arrives on second open, no console errors).
- 2026-11-02 22:55 · claude · status: In Progress → Done
