---
id: PTL-5
title: "Puzzle engine core: grid, solver, uniqueness, seeded generator"
status: In Progress
priority: urgent
project: engine
milestone: Core engine
labels: [engine, feature]
assignee: puzzle-engineer
estimate: 5
parent: null
blocked_by: []
branch: null
created: 2026-11-02
updated: 2026-11-02
---

## User story

As the puzzle engineer, I want a fast, well-tested core engine that can represent a grid, solve it, prove it has exactly one solution and generate puzzles from a seed, so that every puzzle Petal shows is valid, reproducible and fair.

## Acceptance criteria

- [ ] `Packages/SudokuEngine` is a Swift package with no UIKit/SwiftUI dependencies and builds with `swift build`
- [ ] Geometry is data: houses (rows, columns, boxes) are lists of cell indices, so variants can add houses later
- [ ] Candidates are 9-bit masks; peers and house membership are precomputed per geometry
- [ ] The backtracking solver picks the cell with the fewest candidates first (MRV) and solves known hard puzzles in well under 50 ms
- [ ] `countSolutions(limit:)` stops at the limit and distinguishes zero, one and many solutions
- [ ] A seeded RNG (e.g. SplitMix64) makes generation fully deterministic per seed
- [ ] The generator fills a solved grid, then removes clues in symmetric pairs while the solution stays unique
- [ ] A `sudoku-tool` executable can solve, count and generate from the command line, and Swift Testing tests cover all of the above

## QA test points

- `bash scripts/swift-test.sh SudokuEngine` passes.
- `sudoku-tool generate --seed 42` prints the same puzzle on every run; a different seed gives a different puzzle.
- Across 1,000 seeds, every generated puzzle has exactly one solution (`countSolutions(limit: 2) == 1`).
- Known hard puzzles (e.g. "AI Escargot") solve correctly; a contradictory grid reports zero solutions.
- Generated puzzles are rotationally symmetric.

## Plan

_No plan yet._

## Activity

- 2026-11-02 19:38 · brody · created in In Progress
