---
id: PTL-170
title: "Notes mode breaks the game-screen layout (pad floats over tools)"
status: Done
priority: urgent
project: web
milestone: M0 Seedling
labels: [bug, ui]
assignee: ios-engineer
estimate: 1
parent: null
blocked_by: []
branch: null
created: 2026-11-02
updated: 2026-11-02
---

## User story

As Player One, I want to switch pencil notes on and off without the screen falling apart, and to tell the eraser and the pencil apart at a glance.

## Acceptance criteria

- [ ] Toggling Notes never moves the layout: tools row stays visible, pad keeps its size, board stays put
- [ ] Root cause fixed: cell pencil-mark styles scoped to `.cell .notes`; pad state classes renamed so they can't collide
- [ ] Erase looks like an eraser, Notes like a pencil — no two pen-like icons
- [ ] Notes is a clear on/off toggle; centre notes behind a long-press (with a visible badge)

## QA test points

- Chrome (desktop + Android-sized): toggle notes on/off ×5, add corner + centre notes, erase, undo — layout unchanged, no console errors; screenshots before/after.
- Brody re-tests on his Android phone after the next publish.
- Vibe: chill — nothing should ever feel broken

## Plan

_No plan yet._

## Activity

- 2026-11-02 21:39 · claude · created in In Progress
- 2026-11-02 21:39 · claude · comment: Reported by Brody on Android (2026-11-02): 'what does the pen do? it broke on my android when i clicked it and clicked something else'. Reproduced live in Chrome: .pad gets class 'notes' → matches cell rule '.notes{position:absolute;inset:7%…}' → pad absolute, tools hidden behind it, .controls collapses to 46px. Also: Erase (feather) reads as a second pen; Notes is a confusing 3-state cycle. Fix delegated to the PTL-169 builder (same files).
- 2026-11-02 21:42 · ios-engineer · comment: Fixed (uncommitted, in web/): (1) the cell pencil-mark rules were bare '.notes'/'.cnotes' and matched the pad once play.ts toggled pad.notes → pad went position:absolute and collapsed .controls. Scoped them to '.cell .notes'/'.cell .cnotes'; pad state classes renamed to 'pencil'/'pencil-center'; scanned every classList/addTemp state class against unscoped CSS selectors — no other collisions. (2) Erase is now a pink eraser block (blush fill), Notes stays the pencil. (3) Pencil = clear on/off toggle (corner notes) with a glowing tilted on-state; long-press (480 ms, pointer events — works on Android/iOS; contextmenu suppressed) switches corner↔centre and shows a dot badge; 'n' toggles, 'N' switches style. (4) Verified in Chrome at 390×844: notes on/off ×4, corner notes 3+5, long-press → centre, centre notes, erase cleared them, undo restored them; board/tools/pad rects identical before and after (198/585/645, pad static); no console errors. bun test 40/40, typecheck clean.
- 2026-11-02 22:22 · claude · comment: Committed (Brody: 'yes') as dd3e92e on feat/ptl-169-world-modes (40/40 tests in a clean copy). On the private test link https://preview.petal-bloom-1g8.pages.dev for Brody's Android; production untouched. Next: Brody tries it → merge to staging → release.
- 2026-11-02 22:55 · claude · comment: Released in web v0.2.0 (Brody: 'release', 2026-11-02): staging a4b5944 → main 5108eee, tag v0.2.0, live at https://petal-bloom-1g8.pages.dev (verified: update arrives on second open, no console errors).
- 2026-11-02 22:55 · claude · status: In Progress → Done
