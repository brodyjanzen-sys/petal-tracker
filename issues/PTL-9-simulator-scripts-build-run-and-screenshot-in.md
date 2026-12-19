---
id: PTL-9
title: "Simulator scripts: build, run & screenshot in one command"
status: Ready to Merge
priority: high
project: foundations
milestone: M0 Seedling
labels: [infra]
assignee: ios-engineer
estimate: 2
parent: null
blocked_by: [PTL-8]
branch: milestone/foundations-m0
created: 2026-11-02
updated: 2026-12-18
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

**Milestone:** M0 Seedling, ticket 5. Blocked by PTL-8.

**Approach.** Two small bash scripts on top of PTL-8's `scripts/env.sh` (default simulator, `DEVELOPER_DIR`, never `sudo xcode-select`):
- `scripts/run-sim.sh [simulator name]`: boot the simulator if needed, build with the same `xcodebuild` call as `app-test.sh` (derived data under `out/`), install, launch `com.brodyjanzen.petal`, bring Simulator.app forward.
- `scripts/shoot.sh <name> [--dark]`: set the booted simulator's appearance, `xcrun simctl io booted screenshot` to `out/screens/<name>.png` (gitignored via `out/`).
- Friendly, plain-language errors with what to do and a non-zero exit when there is no full Xcode (`PETAL_HAS_XCODE=0`), no iOS runtime, or no simulator of that name.

**Touches:** `scripts/run-sim.sh`, `scripts/shoot.sh` (new), `docs/local-dev.md` (everyday commands).
**Tests & screenshots:** both scripts from a shut-down simulator; the PNG written and read; a run with `DEVELOPER_DIR` pointed at Command Line Tools shows the helpful message and exits non-zero.
**`playtest`:** no. **Calm risks:** none. **Vibe check:** chill, trying a change is one command.

Part of the foundations master plan: tracker/plans/foundations.md

## Activity

- 2026-11-02 19:52 · claude · created in Todo
- 2026-12-18 16:49 · claude · plan revised
- 2026-12-18 16:49 · claude · status: Todo → Awaiting Approval
- 2026-12-18 16:49 · brody · status: Awaiting Approval → Ready for Development
- 2026-12-18 16:49 · brody · comment: approved in chat — master plan
- 2026-12-18 22:47 · claude · status: Ready for Development → In Progress
- 2026-12-18 22:47 · claude · branch: none → milestone/foundations-m0
- 2026-12-18 22:49 · claude · comment: Built on milestone/foundations-m0 (a78995a). From a shut-down simulator: run-sim.sh woke it, built, installed and launched Petal in ~8 s. shoot.sh wrote out/screens/ptl9-dawn.png and ptl9-moonlight.png (--dark), both read, and put the simulator back in light mode. With DEVELOPER_DIR=/Library/Developer/CommandLineTools all three scripts print a fix-it message and exit 1; a missing simulator name falls back to the first iPhone. Found: Xcode 27.3 has no Simulator.app; DeviceHub.app (Xcode/Contents/Applications) replaces it, so run-sim.sh opens DeviceHub (Simulator.app on older Xcodes).
- 2026-12-18 22:52 · claude · status: In Progress → QA
- 2026-12-18 22:52 · claude · comment: built on milestone/foundations-m0
- 2026-12-18 22:56 · claude · comment: merged into project/foundations as 60428ad
- 2026-12-18 22:56 · claude · status: QA → Ready to Merge
