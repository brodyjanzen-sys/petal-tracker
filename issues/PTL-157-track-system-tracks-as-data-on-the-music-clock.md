---
id: PTL-157
title: "Track system: tracks as data on the music clock"
status: Todo
priority: urgent
project: sound
milestone: M1 First Bloom
labels: [audio, infra, differentiator]
assignee: sound-designer
estimate: 5
parent: null
blocked_by: [PTL-44]
branch: null
created: 2026-11-02
updated: 2026-11-02
---

## User story

As Player One, I want the music to feel like one piece that my playing belongs to, whichever track I choose.

## Acceptance criteria

- [ ] Track spec format (audio.md §2) loaded from `audio/tracks/*.json`, validated on load (unknown instruments/chords rejected in tests)
- [ ] The music clock exposes beat, bar, current chord and next downbeat to every cue and to animation
- [ ] Switching tracks crossfades on a bar line; no clicks, no tempo jumps
- [ ] Shared by native (PetalAudio) and web (`web/src/audio`)

## QA test points

- Unit tests: spec parsing, chord-at-time lookup across the progression loop, bar-aligned switch timing.
- Device: switch Dawn Garden → Lavender Rain mid-puzzle; it lands on the bar and sounds seamless.
- Vibe: relaxing · fun

## Plan

_No plan yet._

## Activity

- 2026-11-02 20:03 · claude · created in Todo
- 2026-11-02 20:03 · claude · blocked_by: +PTL-44
