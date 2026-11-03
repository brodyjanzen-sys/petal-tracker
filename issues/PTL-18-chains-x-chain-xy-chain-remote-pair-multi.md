---
id: PTL-18
title: "Chains: X-Chain, XY-Chain, remote pair, multi-colouring, AIC / nice loops"
status: Todo
priority: high
project: engine
milestone: M1 First Bloom
labels: [engine, parity, differentiator]
assignee: puzzle-engineer
estimate: 8
parent: null
blocked_by: [PTL-17]
branch: null
created: 2026-11-02
updated: 2026-11-02
---

## User story

As Player One, I want even the hardest puzzles to explain themselves step by step, so a logical path always exists and 'guess' is never a hint.

## Acceptance criteria

- [ ] X-Chain, XY-Chain, Remote Pair, Multi-Colouring and AIC/Nice Loop (incl. discontinuous) as steps with their link chains as data for animation
- [ ] On a corpus of Expert/Master puzzles, the logical solver completes ≥99% without falling back; failures are logged, never offered as hints
- [ ] Chain search bounded so hints return in ≤150 ms on device
- [ ] Soundness + golden suites extended

## QA test points

- Soundness suite over ≥1,000 generated hard puzzles passes — show output.
- Release `sudoku-tool grade` timing for chain-heavy puzzles recorded.
- Parity: TQ-23, TQ-24, TQ-25, TQ-26, TQ-27, TQ-28
- Vibe: relaxing (never stuck)

## Plan

_Plan via /ticket-plan._

## Activity

- 2026-11-02 19:52 · claude · created in Todo
- 2026-11-02 20:34 · claude · comment: Partly delivered early in PTL-6: X-Chain and XY-Chain implemented. Remaining: remote pair, multi-colouring, AIC / nice loops, ALS — target is cutting the 14.5% beyond-logic share so a logical next step always exists.
