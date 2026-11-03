---
id: PTL-9
title: "Simulator scripts: build, run & screenshot in one command"
status: Todo
priority: high
project: foundations
milestone: M0 Seedling
labels: [infra]
assignee: ios-engineer
estimate: 2
parent: null
blocked_by: [PTL-8]
branch: null
created: 2026-11-02
updated: 2026-11-02
---

## User story

As Brody, I want `bash scripts/run-sim.sh` to build and open the app in the simulator and `bash scripts/shoot.sh <name>` to save a screenshot, so trying a change takes one command.

## Acceptance criteria

- [ ] `scripts/run-sim.sh` boots a named simulator if needed, builds, installs and launches the app
- [ ] `scripts/shoot.sh <name>` saves `out/screens/<name>.png` (gitignored)
- [ ] Both use `scripts/env.sh` (no `sudo xcode-select`)
- [ ] Clear, friendly errors when Xcode or the simulator runtime is missing

## QA test points

- Run both scripts from a clean state; show the PNG was written and Read it.
- Run with Xcode absent (CLT only) → helpful message, non-zero exit.
- Vibe: chill

## Plan

_Plan via /ticket-plan._

## Activity

- 2026-11-02 19:52 · claude · created in Todo
