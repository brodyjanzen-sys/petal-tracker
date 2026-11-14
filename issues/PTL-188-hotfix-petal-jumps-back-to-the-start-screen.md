---
id: PTL-188
title: "Hotfix: Petal jumps back to the start screen while she plays (iPhone)"
status: Done
priority: urgent
project: web
milestone: M0 Seedling
labels: [bug, audio, perf, playtest]
assignee: sound-designer
estimate: 3
parent: null
blocked_by: []
branch: null
created: 2026-11-02
updated: 2026-11-13
---

## User story

As Player One, I want to play the Journey without Petal suddenly jumping back to the start screen.

## Acceptance criteria

- [x] Every per-note audio chain disconnects itself when it ends (all voices, beat/rush hits, UI ticks); a polyphony cap protects against bursts
- [x] Hidden views stop animating and leave the compositor (`display:none` after fade); no heavy world layers render under the board
- [x] If iOS restarts the app anyway, Petal resumes exactly where she was (same screen, same puzzle) without the "touch to bloom" splash; music wakes on her first touch
- [x] A small on-device diagnostics log (restarts + errors) Brody can open from Settings to confirm the fix

## QA test points

- Unit test: a voice's nodes are disconnected after `onended` (mock AudioContext); polyphony cap.
- Chrome: long automated play session with the Rush forced — audio node count stays flat (instrumented counter), no console errors; reload mid-puzzle resumes the board directly.
- Device: Player One plays the Journey for 20+ minutes on her iPhone without a reset.
- Vibe: chill — nothing should ever yank her out of a puzzle

## Plan

_No plan yet._

## Activity

- 2026-11-02 23:13 · claude · created in In Progress
- 2026-11-02 23:13 · claude · comment: Brody (2026-11-02): 'shes playing it but it keeps resetting back to the start screen randomly' — 'shes on journey, playing as add to home screen open as web app' — 'shes not minimizing it though, shes actively playing the board'. No code reloads the page; a reload mid-play on iOS = WebContent process killed. Prime suspect: WebKit keeps finished per-note Web Audio chains connected (Chrome GCs them), so nodes accumulate during play (worse in the Rush) → memory/CPU → jetsam. Secondary: hidden home world keeps animating under the board. Journey progress is safe (journeyGame resumes the unsolved game).
- 2026-11-02 23:17 · sound-designer · comment: Audio fix committed 5eac17a: Chain lifetime helper on every voice/hit/pad/ambience/engine cue; POLYPHONY 48 budget (placements/marks exempt); 21 new tests incl. a fake-WebAudio test that every graph disconnects fully and never the bus (it caught a double-wrap bug that would have kept chains alive).
- 2026-11-02 23:24 · sound-designer · comment: Verified in Chrome (Rush stage 2 + an automated player placing/erasing every 0.45 s, ~100 s each). BEFORE v0.2.0 (her live link): 13,879 audio nodes created, 0 ever disconnected (~140/s accumulating ≈ 500k/hour). AFTER f2ca611: 13,953 created, 13,694 disconnected; still-connected flat at 226–298 (≈25 permanent buses + what's sounding); live chains 24–32, peak 47, 0 skipped. Reload mid-puzzle → straight back on the same board (30 digits), no splash; first touch wakes the music (ctx running). App health sheet renders (Settings → long-press 'Petal 0.2.1'). Tests 100/100, typecheck clean, build ok, no console errors. Needs her iPhone: play the Journey 20+ min; then check App health shows 0 unexpected restarts.
- 2026-11-02 23:26 · claude · comment: Lead verification: 100/100 tests, typecheck clean, build ok. Independent 30 s stress (Rush forced, 98 placements): created 769 / disposed 742, live 25–38, peak 50 — bounded. Resume-on-reload confirmed (landed on the board). On the test link; awaiting Brody's 'release' (hotfix from main → v0.2.1).
- 2026-11-02 23:27 · claude · comment: Released as v0.2.1 (Brody: 'release'): main ee13758, tag v0.2.1, her link serves app-gbiaw5q7.js; merged back into staging. Gate: tracker valid, tk 13/13, web 100/100, typecheck clean. Stays in QA until Player One plays ~20 min of Journey on her iPhone and App health shows 0 unexpected restarts.
- 2026-11-02 23:27 · claude · status: In Progress → QA
- 2026-11-03 02:31 · qa-playtester · comment: WebKit soak (Playwright WebKit 27.2, iPhone 15 Pro profile, automated Journey play) on v0.2.1: A full app 8 min — WebContent 238→492 MB (+18 MB/min, no plateau), CPU web 95% / GPU-proc 86%; B no audio +5.4 MB/min (CPU 81/90); C reduced motion + no sky/FX +17 MB/min but CPU 30/40; D Isle idle flat (+1.5, CPU 11%); F board w/o moves flat; micro: pure node churn with disposal flat (152 MB). Causes fixed on fix/ptl-188b-webkit-soak: (1) per-frame style churn — --breath on #play every frame (inherited prop → ~1,900-element recalc) driving an animated 22–86px blur aura + soft-light blend; getComputedStyle per frame/particle in the canvases; 60 fps full-screen canvases → composited opacity layers, cached colours, 30 fps canvases (A after: CPU web 28% / GPU 49%). (2) audio: light renditions for Rush arps/sparkles, shared panners, onended cleared. (3) an audio clock that stalls while 'running' makes every note leak (reproduced: 666 live sounds) → stall guard + 12 s wall-clock expiry for one-shots; verified live with a frozen clock (sounds bounded 5–14, 42 released). Memory still rises ~12–16 MB/min during active play in desktop WebKit even with no sounds (likely lazy GC on a 64 GB Mac; unproven) → App health 0.2.2 now records uptime, Rush stage, sounds, audio state, DOM/anims and moves at each heartbeat and logs the previous session's snapshot on an unexpected restart. Needs her iPhone to confirm.
- 2026-11-03 07:57 · claude · comment: Released in web v0.2.2 (Brody: 'release when done', 2026-11-03): main 7b91b8e, tag v0.2.2, live on her link + test link; second open verified, no console errors. Gate: tracker valid, tk 13/13, web 127/127, typecheck clean, engine ✓.
- 2026-11-03 07:57 · claude · comment: WebKit soak (iPhone 15 Pro profile) on v0.2.2: CPU web/gpu 32%/45% (was 95%/86%), audio ≤48 live, DOM/timers/listeners flat — but page memory still rises (~189→418 MB in 3 min; fork's 8-min run +16.5 MB/min). Unexplained (possibly desktop WebKit lazy GC). Next: Brody's Safari Web Inspector session with her iPhone (memory timeline), App health after ~20 min Journey. Mitigation idea if it's real: recycle the AudioContext between puzzles.
- 2026-11-13 22:28 · brody · comment: Brody (2026-11-13, chat): 'all good' — no more jumping back to the start screen on her iPhone (playtest on her phone, through v0.2.2–v0.3.0).
- 2026-11-13 22:28 · claude · status: QA → Done
