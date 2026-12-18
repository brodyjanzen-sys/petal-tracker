---
id: PTL-8
title: "App shell: XcodeGen project, app target & package wiring"
status: Todo
priority: urgent
project: foundations
milestone: M0 Seedling
labels: [infra]
assignee: ios-engineer
estimate: 5
parent: null
blocked_by: [PTL-4]
branch: null
created: 2026-11-02
updated: 2026-11-02
---

## User story

As Brody, I want a real iPhone app that builds from a text-defined project and boots to a calm, empty screen with our packages wired in, so every feature has a home to land in.

## Acceptance criteria

- [ ] `App/project.yml` (XcodeGen) generates `Petal.xcodeproj`; the generated project is gitignored and never hand-edited
- [ ] The app target (iOS 26+, Swift 6 strict concurrency, bundle id `com.brodyjanzen.petal`, simulator only, no signing team yet) launches to a soft, wordless Dawn-sky placeholder screen, Moonlight in dark mode
- [ ] `SudokuEngine` and a new seed `Packages/PetalKit` (the Dawn and Moonlight sky tokens only; PTL-33 grows it later) are linked; the other packages arrive with their own projects. The app calls the engine once at launch (generates a puzzle, off the main thread) to prove the wiring
- [ ] A `PetalTests` target with one Swift Testing test runs under `xcodebuild test`
- [ ] String Catalogs (`Localizable.xcstrings`, `InfoPlist.xcstrings` for the display name) present from day one; no hard-coded user-facing strings
- [ ] `scripts/app-test.sh` runs `xcodegen` + `xcodebuild build test` on the default simulator in one command; the default simulator lives in `scripts/env.sh` (`PETAL_SIM`, closest to her phone, falls back to the first available iPhone)
- [ ] A `#Preview` of the launch view (used by PTL-10's Xcode bridge check)

## QA test points

- `bash scripts/app-test.sh` passes — show output.
- Simulator screenshots of the launch screen in light (Dawn) and dark (Moonlight), inspected.
- Fresh clone → `bash scripts/app-test.sh` works with no manual Xcode steps.
- Vibe: chill (calm, reliable foundations)

## Plan

_Plan via /ticket-plan._

## Activity

- 2026-11-02 19:52 · claude · created in Todo
