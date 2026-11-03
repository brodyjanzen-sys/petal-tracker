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
- [ ] The app target (iOS 26+, Swift 6 strict concurrency) launches to a soft Dawn-gradient placeholder screen
- [ ] `SudokuEngine` and the other local packages are linked; the app calls the engine once at launch (e.g. generates a puzzle) to prove the wiring
- [ ] A `PetalTests` target with one Swift Testing test runs under `xcodebuild test`
- [ ] String Catalog present from day one; no hard-coded user-facing strings

## QA test points

- `xcodegen && xcodebuild -scheme Petal -destination 'platform=iOS Simulator,name=iPhone 17 Pro' build test` passes — show output.
- Simulator screenshot of the launch screen, inspected.
- Fresh clone → `xcodegen` → build works with no manual Xcode steps.
- Vibe: chill (calm, reliable foundations)

## Plan

_Plan via /ticket-plan._

## Activity

- 2026-11-02 19:52 · claude · created in Todo
