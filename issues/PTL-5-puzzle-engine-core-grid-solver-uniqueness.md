---
id: PTL-5
title: "Puzzle engine core: grid, solver, uniqueness, seeded generator"
status: Done
priority: urgent
project: engine
milestone: M0 Seedling
labels: [engine, feature]
assignee: puzzle-engineer
estimate: 5
parent: null
blocked_by: []
branch: feat/ptl-5-engine-core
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

### Approach
Model the grid as 81 cells with houses-as-data (`[[Int]]`), so classic rules and future variants share one code path. Candidates are `UInt16` bitmasks with peers precomputed per geometry. The solver is constraint propagation (singles) plus MRV backtracking; `countSolutions(limit:)` reuses it and stops early. A SplitMix64 RNG drives a randomised solve to produce a full grid, then a symmetric clue-removal pass checks uniqueness after each removed pair and restores the pair when uniqueness breaks.

### Files / areas
- `Packages/SudokuEngine/Package.swift`
- `Sources/SudokuEngine/` — `Geometry.swift`, `Grid.swift`, `Candidates.swift`, `Solver.swift`, `RNG.swift`, `Generator.swift`
- `Sources/sudoku-tool/` — CLI with `solve`, `count`, `generate`
- `Tests/SudokuEngineTests/` — Swift Testing suites (geometry, solver, uniqueness, determinism, symmetry)

### Branch
`feat/ptl-5-engine-core`

### QA
`bash scripts/swift-test.sh SudokuEngine`; the 1,000-seed uniqueness and determinism tests; a timing check on a hard-puzzle set in a release build (`swift test -c release --filter Benchmark`).

### Vibe check
Relaxing: a fair, unique puzzle every time means she never hits a dead end that isn't her own.

## Activity

- 2026-11-02 19:38 · brody · created in In Progress
- 2026-11-02 19:38 · puzzle-engineer · plan written
- 2026-11-02 19:38 · puzzle-engineer · branch: none → feat/ptl-5-engine-core
- 2026-11-02 19:46 · brody · milestone: Core engine → M0 Seedling
- 2026-11-02 20:34 · claude · comment: Implemented on feat/ptl-5-engine-core @ 1851120 (puzzle-engineer). 45 tests pass. Release perf (M2 Ultra): solve+uniqueness AI Escargot 0.28 ms; generation 0.3–0.6 ms/puzzle. Note: debug test-speed fix 6e61b9c lives on the PTL-6 branch — cherry-pick if PTL-5 merges alone. /code-review not yet run (runs once in /ticket-work).
- 2026-11-02 21:08 · claude · comment: Merged to staging as 2d6236d (Brody: 'commit and merge them all'). Gate after merge: 45 tests ✓.
- 2026-11-02 21:08 · claude · status: In Progress → Done
