---
id: PTL-4
title: "Install Xcode & the iOS toolchain"
status: Todo
priority: urgent
project: foundations
milestone: Toolchain
labels: [human, infra]
assignee: brody
estimate: 2
parent: null
blocked_by: []
branch: null
created: 2026-11-02
updated: 2026-11-02
---

## User story

As Brody, I want Xcode and the iOS tools installed on my Mac, so that agents can build the app, run it in the simulator and, later, install it on her phone.

## Acceptance criteria

- [ ] Xcode installed (Mac App Store, or the `.xip` from developer.apple.com as in `docs/local-dev.md`) and opened once so it finishes installing components
- [ ] `sudo xcode-select -s /Applications/Xcode.app` run, so plain `xcodebuild` works in any terminal (our scripts also find Xcode on their own via `scripts/env.sh`)
- [ ] License accepted (`sudo xcodebuild -license accept`, or by agreeing when Xcode first opens)
- [ ] An iOS Simulator runtime installed (Xcode › Settings › Components) and an iPhone simulator boots
- [ ] `brew install xcodegen swiftlint swiftformat` done; each tool prints a version (Xcode also ships Apple's `swift-format`)
- [ ] Versions recorded on this issue with `scripts/tk comment PTL-4 "…"`

## QA test points

- `xcodebuild -version` prints an Xcode version, not an error about Command Line Tools.
- `xcrun simctl list runtimes` lists an iOS runtime.
- `xcodegen --version`, `swiftlint version` and `swiftformat --version` all succeed.
- `bash scripts/swift-test.sh` still passes with full Xcode selected.

## Plan

_No plan yet._

## Activity

- 2026-11-02 19:38 · brody · created in Todo
