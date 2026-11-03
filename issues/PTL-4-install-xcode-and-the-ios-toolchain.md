---
id: PTL-4
title: "Install Xcode & the iOS toolchain"
status: Todo
priority: urgent
project: foundations
milestone: M0 Seedling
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

### Approach
A human step: the download needs Brody's Apple ID and the install prompts need his Mac password, so an agent walks him through it in plain language and records each step in `docs/devlog.md`. `docs/local-dev.md` § One-time setup is the step-by-step; if it and this ticket ever disagree, the doc wins and this ticket is updated.

1. Install Xcode (App Store, or the `.xip` from developer.apple.com) — a long download, so start it first.
2. Open Xcode once: agree to the license, add the iOS platform (simulator) when offered.
3. Terminal: `sudo xcode-select -s /Applications/Xcode.app`.
4. Terminal: `brew install xcodegen swiftlint swiftformat`.
5. Paste the version output into `scripts/tk comment PTL-4 "…"`, then Brody moves this to Done.

### Files / areas
None in the repo — machine setup only (plus a `docs/devlog.md` entry).

### Branch
None — no code changes.

### Unblocks
The app shell (XcodeGen project + SwiftUI target) and the `xcodebuild test` step of the QA gate (PTL-7).

### QA
Run the version commands in the QA test points; an agent re-runs `bash scripts/swift-test.sh` afterwards.

### Vibe check
Chill: one sitting with a cup of tea, no surprises; the agent explains every prompt before it appears.

## Activity

- 2026-11-02 19:38 · brody · created in Todo
- 2026-11-02 19:38 · ios-engineer · plan written
- 2026-11-02 19:46 · brody · milestone: Toolchain → M0 Seedling
