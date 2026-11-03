---
id: PTL-188
title: "Hotfix: Petal jumps back to the start screen while she plays (iPhone)"
status: In Progress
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
updated: 2026-11-02
---

## User story

As Player One, I want to play the Journey without Petal suddenly jumping back to the start screen.

## Acceptance criteria

- [ ] Every per-note audio chain disconnects itself when it ends (all voices, beat/rush hits, UI ticks); a polyphony cap protects against bursts
- [ ] Hidden views stop animating and leave the compositor (`display:none` after fade); no heavy world layers render under the board
- [ ] If iOS restarts the app anyway, Petal resumes exactly where she was (same screen, same puzzle) without the "touch to bloom" splash; music wakes on her first touch
- [ ] A small on-device diagnostics log (restarts + errors) Brody can open from Settings to confirm the fix

## QA test points

- Unit test: a voice's nodes are disconnected after `onended` (mock AudioContext); polyphony cap.
- Chrome: long automated play session with the Rush forced — audio node count stays flat (instrumented counter), no console errors; reload mid-puzzle resumes the board directly.
- Device: Player One plays the Journey for 20+ minutes on her iPhone without a reset.
- Vibe: chill — nothing should ever yank her out of a puzzle

## Plan

_No plan yet._

## Activity

- 2026-11-02 23:13 · claude · created in In Progress
