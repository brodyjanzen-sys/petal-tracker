---
id: PTL-48
title: "Soft UI sounds: mistake sigh, firefly, petals into the jar"
status: Todo
priority: medium
project: sound
milestone: M1 First Bloom
labels: [audio]
assignee: sound-designer
estimate: 2
parent: null
blocked_by: [PTL-45]
branch: null
created: 2026-11-02
updated: 2026-11-02
---

## User story

As Player One, I want feedback sounds that are gentle — a sigh, not a buzzer.

## Acceptance criteria

- [ ] Mistake sigh (two-note downward glide, quiet), hint firefly twinkles, petal plinks capped in pitch, tiny UI ticks
- [ ] All in key; all faded

## QA test points

- Ear check on device; check-calm has no buzzer-like assets.
- Parity: AU-06
- Vibe: relaxing

## Plan

_Plan via /ticket-plan._

## Activity

- 2026-11-02 19:52 · claude · created in Todo
- 2026-11-02 20:03 · claude · comment: All UI sounds go through the harmonizer (PTL-158): pitched to the current chord, quantized where decorative.
