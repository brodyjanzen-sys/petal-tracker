---
id: PTL-22
title: "Puzzle bank: pre-graded puzzles bundled per tier"
status: Todo
priority: high
project: engine
milestone: M1 First Bloom
labels: [engine, perf]
assignee: puzzle-engineer
estimate: 3
parent: null
blocked_by: [PTL-6]
branch: null
created: 2026-11-02
updated: 2026-11-02
---

## User story

As Player One, I want hard puzzles to open instantly, so I never wait for one to be made.

## Acceptance criteria

- [ ] `sudoku-tool` exports a compact graded bank (e.g. 500 per tier) with fingerprints
- [ ] Bundled as a resource in the engine (or app) and loaded lazily
- [ ] Background top-up from the on-device generator when a tier runs low
- [ ] Every bank puzzle re-verified unique at build time

## QA test points

- Test loads the bank, checks uniqueness of a sample and tier labels.
- Bank size and load time recorded.
- Parity: PD-01, PD-02
- Vibe: chill

## Plan

_Plan via /ticket-plan._

## Activity

- 2026-11-02 19:52 · claude · created in Todo
- 2026-11-02 20:34 · claude · comment: Engine ready to build the bank: generate(difficulty:) runs 4.6–17.9 ms per puzzle in release. The web app (PTL-154) currently ships a 700-puzzle bank graded by its JS engine — regenerate it from the Swift engine (sudoku-tool) for a single source of truth.
