---
id: PTL-159
title: "Responsive music: the track listens to how she plays"
status: Todo
priority: urgent
project: sound
milestone: M1 First Bloom
labels: [audio, delight, differentiator, playtest]
assignee: sound-designer
estimate: 5
parent: null
blocked_by: [PTL-157, PTL-50]
branch: null
created: 2026-11-02
updated: 2026-11-02
---

## User story

As Player One, I want the music to notice how I'm playing — fill out as the board fills, breathe when I pause, hold its breath before a row completes — so it feels alive and with me.

## Acceptance criteria

- [ ] Layers by fill %, crossfaded over 2 bars (with PTL-50)
- [ ] Arp density follows pace (none → 8ths → 16ths)
- [ ] A house at 8/9 moves the pad to a suspended voicing; completing it resolves before the arpeggio
- [ ] Idle thinning at 20 s / 60 s; any touch restores on the next bar
- [ ] Mistake filter dip, hint duck, solve cadence on the next downbeat, night variant, column panning

## QA test points

- Unit tests on the signal → parameter mapping (pure functions).
- Device playtest script: slow play vs quick play; leave a row at 8/9 and listen; pause for a minute.
- Vibe: chill · relaxing · fun

## Plan

_No plan yet._

## Activity

- 2026-11-02 20:03 · claude · created in Todo
- 2026-11-02 20:03 · claude · blocked_by: +PTL-157 +PTL-50
