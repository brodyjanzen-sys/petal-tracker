---
id: PTL-187
title: "Android: page overflows the screen; mode badge off the board"
status: Done
priority: urgent
project: web
milestone: M0 Seedling
labels: [bug, ui]
assignee: ios-engineer
estimate: 1
parent: null
blocked_by: []
branch: feat/ptl-185-the-rush
created: 2026-11-02
updated: 2026-11-02
---

## User story

As Player One (and Brody on Android), I want Petal to fit my screen exactly — nothing scrolls, everything centred.

## Acceptance criteria

- [x] Document never wider/taller than the viewport on any screen (decorative layers clipped at the root and per view)
- [x] Android Chrome can't zoom out to fit overflow (`minimum-scale=1`)
- [x] The "+petals" label never parks off-screen
- [x] Mode badge moved from the board's corner to beside the title (Brody: "why is there a flower on the upper right of the board?")

## QA test points

- Phone-sized frames (290×640): document = viewport on start screen, Journey and game screen; start flower centred; badge beside title.
- Brody re-tests on his Android via the test link.
- Vibe: chill — it should just fit

## Plan

_No plan yet._

## Activity

- 2026-11-02 22:50 · claude · created in In Progress
- 2026-11-02 22:50 · claude · comment: Brody on Android (2026-11-02): 'it takes up more than one screen, scrolls vertical and horizontal. the start button isn't centred' + the seal question. Root cause: decorative layers (.lightwash, .wisps, mist, .rays, .gain) extended ~50px past the viewport; Android Chrome zooms out to fit overflow. Fixed + verified in 290×640 frames (doc = viewport).
- 2026-11-02 22:51 · claude · comment: Combined on feat/web-batch-2 @ e5d7a3b (Rush + Android fit + tutorial/profile/guide; clean merge). Lead check: 71/71 tests, typecheck clean, build ok; phone-frame 290×640: document = viewport, tutorial hello renders. On the test link https://preview.petal-bloom-1g8.pages.dev. Her link untouched.
- 2026-11-02 22:55 · claude · comment: Released in web v0.2.0 (Brody: 'release', 2026-11-02): staging a4b5944 → main 5108eee, tag v0.2.0, live at https://petal-bloom-1g8.pages.dev (verified: update arrives on second open, no console errors).
- 2026-11-02 22:55 · claude · status: In Progress → Done
