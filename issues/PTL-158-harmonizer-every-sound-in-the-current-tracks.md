---
id: PTL-158
title: "Harmonizer: every sound in the current track's chord and beat"
status: Todo
priority: urgent
project: sound
milestone: M1 First Bloom
labels: [audio, delight, differentiator, playtest]
assignee: sound-designer
estimate: 3
parent: null
blocked_by: [PTL-157]
branch: null
created: 2026-11-02
updated: 2026-11-02
---

## User story

As Player One, I want every sound I make to fit the music, so playing feels like adding notes to a song rather than setting off effects.

## Acceptance criteria

- [ ] Placement: digit note within 20 ms plus a quiet chord-tone harmony note below; clashing notes re-voiced (audio.md §3)
- [ ] Arpeggios, petals, hint, level-up cues quantized to the beat and re-voiced to the current chord
- [ ] Mistake sigh from the chord's 3rd to its root; undo/erase glide between chord tones; UI ticks pitched to the root
- [ ] Digit-complete adds a sustained voice to the pad
- [ ] Unit test: for every chord in every shipped track and every digit, the voiced notes contain no semitone clash with chord tones

## QA test points

- Unit tests above; a "listen" dev page/screen that fires every cue over each chord.
- Device: 50 placements in a row stay pleasant; nothing ever sounds out of key.
- Vibe: relaxing · fun

## Plan

_No plan yet._

## Activity

- 2026-11-02 20:03 · claude · created in Todo
- 2026-11-02 20:03 · claude · blocked_by: +PTL-157
