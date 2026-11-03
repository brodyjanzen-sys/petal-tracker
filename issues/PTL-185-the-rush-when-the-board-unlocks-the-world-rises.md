---
id: PTL-185
title: "The Rush: when the board unlocks, the world rises with her"
status: Done
priority: urgent
project: web
milestone: M0 Seedling
labels: [audio, motion, delight, differentiator, playtest]
assignee: sound-designer
estimate: 8
parent: null
blocked_by: []
branch: feat/ptl-185-the-rush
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
- 2026-11-02 22:38 · sound-designer · comment: Built in web/ (uncommitted, not deployed). Engine: web/src/engine/momentum.ts — openness() (singles-only solvable, computed on givens + her correct digits), singlesAvailable(), a pure energy reducer (Searching→Opening→Rush→Final; Opening needs open + ≥8 empties + ≥30% progress; Rush needs a later placement with a run of ≥3 correct moves ≤12 s apart; Final at ≤6 empties; idle eases after 15 s, floor 0.2, Rush→Opening after 30 s still; a mistake ×0.8 and resets the run; hints neutral; release on solve/leave fades smoothly). 18 new tests (58/58 total), typecheck clean. Music: per-track rush blocks (Dawn: brushes kit, Lavender: lo-fi rain groove, Music Box: celesta waltz pulse + pizz bounce); lift = riser + brush roll + shimmer/kick/chord sparkle landing on the next downbeat; faster harmony from a bar line; walking bass; 16th arps; tempo glide (+4–6 BPM over ~4 bars); third-above placement voicing; sparkle tails; final-approach twinkles; master ≤ +1.9 dB; beat halves at 20 s still and rests at 45 s. Fixed a latent drift bug in reanchorTempo (anchored on a swung step). Visual: --energy aura/ring per mode, faster breathing, downbeat pearly sweep, bigger blooms, near-done pebbles glow; sky wind/petal gust/warm glow/night fireflies/more shooting stars; --wind speeds Isle flags/water/bob. Dev: Settings › Dev · Rush 0–3 (?dev) or __petal.rush(n). Verified in Chrome (Dawn + Moonlight, all four stages + a real Gentle play-through to the bloom). Needs Brody's ears; Reduce Motion checked by code only.
- 2026-11-02 22:40 · claude · branch: none → feat/ptl-185-the-rush
- 2026-11-02 22:40 · claude · comment: Brody: 'yes' (commit + combine + preview). Committed 5ba9894 on feat/ptl-185-the-rush (on top of dd3e92e). Lead check: 58/58 tests, typecheck clean, build ok; rush stage 2 screenshot in Today's Bloom (gold aura, petals) — no console errors. Waiting on PTL-171 branch to combine.
- 2026-11-02 22:51 · claude · comment: Combined on feat/web-batch-2 @ e5d7a3b (Rush + Android fit + tutorial/profile/guide; clean merge). Lead check: 71/71 tests, typecheck clean, build ok; phone-frame 290×640: document = viewport, tutorial hello renders. On the test link https://preview.petal-bloom-1g8.pages.dev. Her link untouched.
- 2026-11-02 22:55 · claude · comment: Released in web v0.2.0 (Brody: 'release', 2026-11-02): staging a4b5944 → main 5108eee, tag v0.2.0, live at https://petal-bloom-1g8.pages.dev (verified: update arrives on second open, no console errors).
- 2026-11-02 22:55 · claude · status: In Progress → Done
