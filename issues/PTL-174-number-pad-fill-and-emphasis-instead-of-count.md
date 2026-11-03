---
id: PTL-174
title: "Number pad: fill & emphasis instead of count dots"
status: Done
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
- 2026-11-02 22:03 · ios-engineer · comment: Done (uncommitted): pebbles drop the 3×3 dots; a fill level rises from the bottom (translateY spring, clipped by the pebble) with placed/9 in --pfill (dawn: accent/pebble mix; moon: #6A5CA8 so light digits keep ≥4.5:1; lighter in pencil mode for ink-soft digits); 1–2 left → bold numeral + glow breathing with the music clock (static under Reduce Motion); done → flower. aria-label keeps the real count ('2, one left'). Screenshotted a mixed pad (done / 8 of 9 / 6 of 9 / low) in Moonlight and Dawn.
- 2026-11-02 22:22 · claude · comment: Committed (Brody: 'yes') as dd3e92e on feat/ptl-169-world-modes (40/40 tests in a clean copy). On the private test link https://preview.petal-bloom-1g8.pages.dev for Brody's Android; production untouched. Next: Brody tries it → merge to staging → release.
- 2026-11-02 22:55 · claude · comment: Released in web v0.2.0 (Brody: 'release', 2026-11-02): staging a4b5944 → main 5108eee, tag v0.2.0, live at https://petal-bloom-1g8.pages.dev (verified: update arrives on second open, no console errors).
- 2026-11-02 22:55 · claude · status: In Progress → Done
