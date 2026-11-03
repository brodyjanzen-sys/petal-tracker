---
id: PTL-16
title: "Golden technique tests: ≥5 known positions per technique"
status: Todo
priority: high
project: engine
milestone: M1 First Bloom
labels: [engine]
assignee: puzzle-engineer
estimate: 3
parent: null
blocked_by: [PTL-6]
branch: null
created: 2026-11-02
updated: 2026-11-02
---

## User story

As Brody, I want every hint technique proven against well-known positions, so Petal never teaches her something wrong.

## Acceptance criteria

- [ ] ≥5 positions per implemented technique with exact expected placements/eliminations (HoDoKu/SudokuWiki-style references)
- [ ] Tests live in `Packages/SudokuEngine/Tests` and run in `swift-test.sh`
- [ ] A failing position names the technique and the mismatched candidates clearly

## QA test points

- `bash scripts/swift-test.sh SudokuEngine --filter Golden` passes — show output.
- Parity: HE-06
- Vibe: relaxing (trustworthy hints)

## Plan

_Plan via /ticket-plan._

## Activity

- 2026-11-02 19:52 · claude · created in Todo
