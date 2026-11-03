---
id: PTL-185
title: "The Rush: when the board unlocks, the world rises with her"
status: In Progress
priority: urgent
project: web
milestone: M0 Seedling
labels: [audio, motion, delight, differentiator, playtest]
assignee: sound-designer
estimate: 8
parent: null
blocked_by: []
branch: null
created: 2026-11-02
updated: 2026-11-02
---

## User story

As Player One, when the puzzle finally cracks open and I start flying, I want the whole world to rise with me — a beat, a glow, the wind — so that moment feels like magic.

## Acceptance criteria

- [ ] `openness` (singles-only solvable from here) + `singlesAvailable` + an energy state machine (stages Searching → Opening → Rush → Final approach), pure and unit-tested
- [ ] Music: lift on the next downbeat, beat layer enters, moving bass, 16th arps, faster harmony, gentle tempo nudge; per-track `rush` block for Dawn Garden, Lavender Rain, Music Box Dreams
- [ ] Board: glow/rim/breathing/shimmer follow energy; bigger blooms; nearly-done numbers pulse in time
- [ ] World: petal gust on Opening; wind, petal streams, sky warmth, water/flags/trees follow energy; night fireflies
- [ ] Calm-safe: eases when she pauses, a mistake only softens it, ≤ ~2 dB lift, Reduce Motion keeps the music lift only
- [ ] Dev switch to force each stage

## QA test points

- Unit tests for openness + the energy machine; Chrome screenshots of each stage (both skies); no console errors.
- Device playtest (Brody, Android): play a Medium to the turn — did you feel it open?
- Vibe: fun · relaxing — joy, never pressure

## Plan

_No plan yet._

## Activity

- 2026-11-02 22:20 · claude · created in In Progress
- 2026-11-02 22:20 · claude · comment: Brody (2026-11-02): explore the moment the board 'unlocks' — 'a beat starts picking up, animations/glow/shimmer/pulse more intense, and the environment becomes more active'. Spec: docs/game-design/momentum.md.
