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
  - name: Core engine
    description: "Grid geometry, bitmask candidates, MRV solver, solution counting, seeded generator, sudoku-tool."
  - name: Human logic
    description: "Logical solver with human techniques, steps as data, hints and the six-tier grader."
  - name: "Puzzle bank & daily seeds"
    description: "A curated, pre-graded bank and deterministic seeds for the daily puzzle."
  - name: Variant constraints
    description: Extra houses and constraint types that power the variants project.
---

A pure-Swift package (`Packages/SudokuEngine`) with no UI dependencies: houses-as-data grid geometry, bitmask candidates, a fast MRV backtracking solver with solution counting, and a seeded generator that removes clues symmetrically while keeping exactly one solution.

On top of that sits a human-style logical solver that grades puzzles by the techniques a person actually needs, and produces hints as step-by-step data the board can animate. The engine also owns the puzzle bank, deterministic daily seeds and, later, the constraints behind every variant. It is the most test-heavy part of Petal: every puzzle she sees must be unique, fair and honestly graded.
