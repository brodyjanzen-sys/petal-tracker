---
slug: engine
name: Puzzle Engine
icon: "🧩"
lead: puzzle-engineer
status: active
initiative: bloom-1
horizon: now
target: null
milestones:
  - name: "M0 Seedling"
    description: "Core engine (geometry, bitmask candidates, MRV solver, uniqueness, seeded generator, sudoku-tool) and human logic (techniques as data, six-tier grader)."
  - name: "M1 First Bloom"
    description: "Puzzle bank & daily seeds, the hint-ladder and notes APIs, extended techniques so a logical step always exists, golden tests, no-repeat ledger, device performance."
  - name: "M2 The Gift"
    description: "Picture puzzles (shaped givens), 4×4/6×6 geometry, technique practice positions."
  - name: "M3 Wonder"
    description: "Variant constraints (extra houses, cages, lines) and melody puzzles."
---

A pure-Swift package (`Packages/SudokuEngine`) with no UI dependencies: houses-as-data grid geometry, bitmask candidates, a fast MRV backtracking solver with solution counting, and a seeded generator that removes clues symmetrically while keeping exactly one solution.

On top of that sits a human-style logical solver that grades puzzles by the techniques a person actually needs, and produces hints as step-by-step data the board can animate. The engine also owns the puzzle bank, deterministic daily seeds and, later, the constraints behind every variant. It is the most test-heavy part of Petal: every puzzle she sees must be unique, fair and honestly graded.
