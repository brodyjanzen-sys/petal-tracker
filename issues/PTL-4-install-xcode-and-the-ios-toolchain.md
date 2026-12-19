---
id: PTL-4
title: "Install Xcode & the iOS toolchain"
status: Ready to Merge
priority: urgent
project: foundations
milestone: M0 Seedling
labels: [human, infra]
assignee: brody
estimate: 2
parent: null
blocked_by: []
branch: milestone/foundations-m0
created: 2026-11-02
updated: 2026-12-18
---

## User story

As Brody, I want Xcode and the iOS tools installed on my Mac, so that agents can build the app, run it in the simulator and, later, install it on her phone.

## Acceptance criteria

- [ ] Xcode 27 installed (the `.xip` from developer.apple.com as in `docs/local-dev.md`) and opened once so it finishes installing components
- [ ] Plain `xcodebuild` works without `sudo xcode-select` (our scripts find Xcode on their own via `scripts/env.sh`)
- [ ] License accepted (by agreeing when Xcode first opens)
- [ ] An iOS Simulator runtime installed (Xcode › Settings › Components) and an iPhone simulator boots
- [ ] `brew install xcodegen swiftlint` done; each tool prints a version (no formatter in the gate; Xcode ships Apple's `swift-format` if one is ever wanted)
- [ ] Versions recorded on this issue with `scripts/tk comment PTL-4 "…"`, and a `docs/devlog.md` entry

## QA test points

- `xcodebuild -version` prints an Xcode version, not an error about Command Line Tools.
- `xcrun simctl list runtimes` lists an iOS runtime.
- `xcodegen --version` and `swiftlint version` succeed.
- `bash scripts/swift-test.sh` still passes with full Xcode selected.

## Plan

**Milestone:** M0 Seedling, ticket 1 (no blockers). Human step, mostly done.

**Approach.** Already in place (checked 2026-12-18): Xcode 27.3 (27C47) in /Applications and selected, license accepted, iOS 27.3 simulator runtime, `xcodegen` 2.49.1, `swiftlint` 0.65.1; `bash scripts/swift-test.sh` passes with full Xcode (engine 92/92). No `swiftformat`: the gate uses SwiftLint only (master plan § Decisions). Left: re-run the version commands, record them with `scripts/tk comment PTL-4 "…"`, add a devlog entry for the install (it isn't logged yet).

**Touches:** `docs/devlog.md`.
**Tests:** the QA test points' version commands; `bash scripts/swift-test.sh`.
**`playtest`:** no. **Calm risks:** none. **Vibe check:** chill, nothing left for Brody to do but read the versions.

Part of the foundations master plan: tracker/plans/foundations.md

## Activity

- 2026-11-02 19:38 · brody · created in Todo
- 2026-11-02 19:38 · ios-engineer · plan written
- 2026-11-02 19:46 · brody · milestone: Toolchain → M0 Seedling
- 2026-12-18 16:49 · claude · plan revised
- 2026-12-18 16:49 · claude · status: Todo → Awaiting Approval
- 2026-12-18 16:49 · brody · status: Awaiting Approval → Ready for Development
- 2026-12-18 16:49 · brody · comment: approved in chat — master plan
- 2026-12-18 22:18 · brody · status: Ready for Development → In Progress
- 2026-12-18 22:18 · claude · branch: none → milestone/foundations-m0
- 2026-12-18 22:19 · claude · comment: Toolchain recorded 2026-12-18: Xcode 27.3 (27C47) at /Applications/Xcode.app, selected without sudo; Apple Swift 6.4.4; iOS 27.3 simulator runtime (24C64) with iPhone 17/17e/Air/18 Pro/18 Pro Max sims; xcodegen 2.49.1; swiftlint 0.65.1; no swiftformat (SwiftLint only, master plan § Decisions). bash scripts/swift-test.sh with full Xcode: SudokuEngine 92 tests in 14 suites passed. (The move to In Progress above was recorded as brody; it was claude, TK_ACTOR unset.)
- 2026-12-18 22:52 · claude · status: In Progress → QA
- 2026-12-18 22:52 · claude · comment: built on milestone/foundations-m0
- 2026-12-18 22:56 · claude · comment: merged into project/foundations as 60428ad
- 2026-12-18 22:56 · claude · status: QA → Ready to Merge
