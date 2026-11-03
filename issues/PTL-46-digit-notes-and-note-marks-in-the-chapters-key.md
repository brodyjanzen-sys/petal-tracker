---
id: PTL-46
title: "Digit notes & note-marks in the current track's key and chord"
status: Todo
priority: urgent
project: sound
milestone: M1 First Bloom
labels: [audio, delight, playtest]
assignee: sound-designer
estimate: 2
parent: null
blocked_by: [PTL-45]
branch: null
created: 2026-11-02
updated: 2026-11-02
---

## User story

As Player One, I want every digit I place to play a note that always sounds right, so solving turns into music.

## Acceptance criteria

- [ ] Digits 1–9 → major pentatonic degrees over two octaves (per `audio.md` §2); key from the chapter
- [ ] Note-marks play a soft octave-up brush; erase/undo get their gentle sounds
- [ ] Onset ≤20 ms from tap

## QA test points

- Latency measurement on device recorded.
- Unit test of the digit→pitch mapping per key.
- Parity: AU-03
- Vibe: fun · relaxing

## Plan

_Plan via /ticket-plan._

## Activity

- 2026-11-02 19:52 · claude · created in Todo
- 2026-11-02 20:03 · claude · title: "Digit notes & note-marks in the chapter's key" → "Digit notes & note-marks in the current track's key and chord"
