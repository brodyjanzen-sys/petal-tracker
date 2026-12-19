---
id: PTL-8
title: "App shell: XcodeGen project, app target & package wiring"
status: Ready to Merge
priority: urgent
project: foundations
milestone: M0 Seedling
labels: [infra]
assignee: ios-engineer
estimate: 5
parent: null
blocked_by: [PTL-4]
branch: milestone/foundations-m0
created: 2026-11-02
updated: 2026-12-18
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

**Milestone:** M0 Seedling, ticket 4. Blocked by PTL-4.

**Approach.**
- `App/project.yml` (XcodeGen; the generated `Petal.xcodeproj` stays gitignored): app target `Petal`, iOS 26.0, Swift 6 language mode with complete strict concurrency, bundle id `com.brodyjanzen.petal`, display name from PTL-14, simulator only with no signing team (the ship project adds signing). `PetalTests` unit-test target (Swift Testing). Scheme `Petal` with the test action.
- Local packages: `SudokuEngine` and a new **seed `Packages/PetalKit`** (iOS 26 + macOS 26, so it tests with `swift test`): Dawn and Moonlight sky tokens only, a `SkyBackground` view, and a theme that follows the system light/dark setting. PTL-33 grows it into the full token set later. Audio, Progression and World arrive with their projects.
- Launch view: the sky gradient full-bleed, wordless (VoiceOver label from the String Catalog). At launch a small model generates one puzzle with the engine off the main thread to prove the wiring; nothing of it shows yet. A `#Preview` of the launch view for PTL-10.
- `Localizable.xcstrings` and `InfoPlist.xcstrings` from day one. Launch screen background = Dawn sky top (asset-catalog colour).
- `scripts/env.sh` gains the default simulator (`PETAL_SIM`, closest to her phone from PTL-13, falls back to the first available iPhone) and `scripts/app-test.sh` (`xcodegen` + `xcodebuild build test` on it, one command). `.gitignore` already ignores `App/*.xcodeproj`.
- Docs: `docs/local-dev.md` (app-test), `docs/architecture.md` (PetalKit seed).

**Design source:** `design/brief.md` § Colours (Blossom Dawn sky `#D6DBF7` → `#F2DFF0` → `#FFEEDD`; Moonlight `#262449` → `#4A3F7A`), matching `web/src/styles.css`.
**Touches:** `App/` (new: `project.yml`, `Petal/`, `PetalTests/`), `Packages/PetalKit/` (new), `scripts/env.sh`, `scripts/app-test.sh` (new), `docs/local-dev.md`, `docs/architecture.md`.
**Tests & screenshots:** `bash scripts/app-test.sh` output (PetalTests: the launch model produces a valid, uniquely solvable puzzle); `bash scripts/swift-test.sh PetalKit`; simulator screenshots in light and dark, read; a fresh clone in the scratchpad runs `app-test.sh` with no manual Xcode steps.
**`playtest`:** no. **Calm risks:** none (wordless, no motion, no sound). **Vibe check:** chill, a calm dawn sky and nothing else.

Part of the foundations master plan: tracker/plans/foundations.md

## Activity

- 2026-11-02 19:52 · claude · created in Todo
- 2026-12-18 16:49 · claude · plan revised
- 2026-12-18 16:49 · claude · status: Todo → Awaiting Approval
- 2026-12-18 16:49 · brody · status: Awaiting Approval → Ready for Development
- 2026-12-18 16:49 · brody · comment: approved in chat — master plan
- 2026-12-18 22:42 · claude · status: Ready for Development → In Progress
- 2026-12-18 22:42 · claude · branch: none → milestone/foundations-m0
- 2026-12-18 22:47 · claude · comment: Built on milestone/foundations-m0 (853fa62). app-test.sh: BUILD + TEST SUCCEEDED, PetalTests 2/2; PetalKit 5/5; fresh clone in scratchpad passes with no manual steps. Screenshots read: out/screens/ptl8-launch-dawn.png, ptl8-launch-moonlight.png. Deviations from the plan: (1) Xcode requires an AppIcon, so a placeholder icon of the Dawn sky (Moonlight for dark icons) is generated by scripts/tools/sky-icon.py until the art director's icon; (2) the default simulator is an exact 'Petal iPhone 15 Pro' (iOS 27.3), created by scripts/env.sh on first use, since her phone is a 15 Pro (PTL-13); (3) MARKETING_VERSION starts at 0.1.0.
- 2026-12-18 22:52 · claude · status: In Progress → QA
- 2026-12-18 22:52 · claude · comment: built on milestone/foundations-m0
- 2026-12-18 22:56 · claude · comment: merged into project/foundations as 60428ad
- 2026-12-18 22:56 · claude · status: QA → Ready to Merge
