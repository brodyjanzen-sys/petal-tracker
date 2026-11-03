---
id: PTL-6
title: "Logical solver, difficulty grader & hint steps"
status: In Progress
priority: urgent
project: engine
milestone: M0 Seedling
labels: [engine, feature, parity]
assignee: puzzle-engineer
estimate: 8
parent: null
blocked_by: [PTL-5]
branch: feat/ptl-6-logic-grader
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

### Approach
Build on PTL-5's geometry and candidates. Each technique is a small pure function `(Board) -> Step?`, tried in ascending difficulty; the logical solver loops "apply the easiest available step" until solved or stuck. Steps are value types the board can animate and the hint system can show with highlights instead of words. The grader replays the solve and maps the hardest technique (plus step count) onto six tiers. `generate(difficulty:seed:)` draws candidates from PTL-5's generator on a seeded stream and keeps the first that grades to the requested tier, with a bounded number of attempts.

### Files / areas
- `Sources/SudokuEngine/Logic/` — `Technique.swift`, `Step.swift`, one file per technique family, `LogicalSolver.swift`
- `Sources/SudokuEngine/Grader.swift`, `Hints.swift`
- `Sources/sudoku-tool/` — `grade` and `hint` subcommands
- `Tests/SudokuEngineTests/Logic/` — technique fixtures, the soundness property test, tier-exactness tests

### Branch
`feat/ptl-6-logic-grader`

### QA
Fixtures per technique; the soundness property test (logic vs brute force) over many seeds — never weakened to pass; tier-exactness; timing in release mode. Blocked by PTL-5 for the core types: PTL-5 merges into `staging` first.

### Vibe check
Fun and chill: hints teach rather than tell, and difficulty labels are honest, so a "gentle" puzzle really is gentle.

## Activity

- 2026-11-02 19:38 · brody · created in In Progress
- 2026-11-02 19:38 · puzzle-engineer · plan written
- 2026-11-02 19:38 · puzzle-engineer · branch: none → feat/ptl-6-logic-grader
- 2026-11-02 19:46 · brody · milestone: Human logic → M0 Seedling
