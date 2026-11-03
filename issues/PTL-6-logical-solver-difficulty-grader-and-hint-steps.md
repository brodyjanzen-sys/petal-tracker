---
id: PTL-6
title: "Logical solver, difficulty grader & hint steps"
status: In Progress
priority: urgent
project: engine
milestone: Human logic
labels: [engine, feature, parity]
assignee: puzzle-engineer
estimate: 8
parent: null
blocked_by: [PTL-5]
branch: null
created: 2026-11-02
updated: 2026-11-02
---

## User story

As Player One, I want puzzles labelled by how they actually feel to solve, and hints that show me the next logical step, so that I'm always challenged just enough and never stuck or spoiled.

## Acceptance criteria

- [ ] The logical solver applies human techniques in order: full house, naked and hidden singles, pointing and claiming, naked and hidden pairs to quads, X-Wing, Swordfish, XY-Wing, XYZ-Wing, simple colouring and BUG+1
- [ ] Each application is returned as a step value (technique, cells, digits, placements and eliminations) — data, not strings
- [ ] Hints are mistake-first: if the board contains an error, the first hint gently points at it before any technique
- [ ] The grader assigns one of six tiers from the hardest technique needed and the step count
- [ ] `generate(difficulty:seed:)` returns a unique puzzle of exactly the requested tier, deterministically
- [ ] A soundness property test shows logical steps never contradict the brute-force solution across thousands of seeds
- [ ] `sudoku-tool grade` and `sudoku-tool hint` expose grading and hints for debugging

## QA test points

- `bash scripts/swift-test.sh SudokuEngine --filter Logic` passes.
- Every technique has a fixture puzzle that triggers it, and the step it produces is checked.
- Puzzles generated for each tier grade back to exactly that tier (1,000 per tier).
- A deliberately wrong digit makes the next hint point at that cell first.
- Generation time for the hardest tier is acceptable on device (target under 1 s, or served from the puzzle bank).

## Plan

_No plan yet._

## Activity

- 2026-11-02 19:38 · brody · created in In Progress
