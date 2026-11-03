---
id: PTL-43
title: "PetalAudio engine: graph, buses, session & interruptions"
status: Todo
priority: urgent
project: sound
milestone: M1 First Bloom
labels: [audio, infra]
assignee: sound-designer
estimate: 5
parent: null
blocked_by: []
branch: null
created: 2026-11-02
updated: 2026-11-02
---

## User story

As Player One, I want Petal's sound to be instant, polite with my own music, and never glitch after a phone call.

## Acceptance criteria

- [ ] `Packages/PetalAudio`: one AVAudioEngine, buses for music/notes/ambience/UI, master limiter
- [ ] `.ambient` session by default (mixes with her music, obeys the silent switch); setting for Petal's music
- [ ] Engine restarts after interruptions and route changes; suspends in background
- [ ] Render-thread code allocates nothing and takes no locks

## QA test points

- Package tests for the scheduling/model parts on macOS.
- Device check: call interruption and AirPods route change recover cleanly.
- Parity: AU-08
- Vibe: relaxing

## Plan

_Plan via /ticket-plan._

## Activity

- 2026-11-02 19:52 · claude · created in Todo
