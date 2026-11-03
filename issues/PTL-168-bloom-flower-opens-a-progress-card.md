---
id: PTL-168
title: "Bloom flower opens a progress card"
status: Done
priority: high
project: web
milestone: M0 Seedling
labels: [ui, delight, bug]
assignee: ios-engineer
estimate: 1
parent: null
blocked_by: []
branch: null
created: 2026-11-02
updated: 2026-11-02
---

## User story

As Player One, when I tap the little flower with my Bloom number, I want to see how close I am to the next Bloom and what's waiting for me.

## Acceptance criteria

- [x] The Bloom flower opens the same card on the home and game screens (the puzzle stays underneath)
- [x] Card: Bloom level, big flower filling with petals, `into / need` petals, the next gift wrapped (kind icon + Bloom level), and the next song if it isn't the next gift
- [x] Music-box button on the card (the home flower used to open the music box directly)
- [x] Reduce Motion respected

## QA test points

- Chrome: game screen → tap flower → card shows Bloom 1, 0/20, gifts at 2 and 3; no console errors.
- Vibe: fun · girly

## Plan

_No plan yet._

## Activity

- 2026-11-02 21:35 · claude · created in In Progress
- 2026-11-02 21:35 · claude · comment: Brody (2026-11-02): 'the flower with the one in the game screen' doesn't do anything — it only bumped. Fixed: opens the Bloom card everywhere. Verified in Chrome (local build). Uncommitted, unpublished.
- 2026-11-02 22:22 · claude · comment: Committed (Brody: 'yes') as dd3e92e on feat/ptl-169-world-modes (40/40 tests in a clean copy). On the private test link https://preview.petal-bloom-1g8.pages.dev for Brody's Android; production untouched. Next: Brody tries it → merge to staging → release.
- 2026-11-02 22:55 · claude · comment: Released in web v0.2.0 (Brody: 'release', 2026-11-02): staging a4b5944 → main 5108eee, tag v0.2.0, live at https://petal-bloom-1g8.pages.dev (verified: update arrives on second open, no console errors).
- 2026-11-02 22:55 · claude · status: In Progress → Done
