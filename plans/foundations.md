# Foundations: master plan
Status: approved by Brody 2026-12-18. Recon: `staging` b3aa042, 2026-12-18.

**What this project gives her.** Nothing she can see yet, and her web app stays exactly as it is. Underneath, it builds a real Petal app: it opens on the simulator under the name you pick, Claude can see its own work there, and one command says whether a change is safe before it goes anywhere near her.
**Vibe check:** *chill* (a calm, reliable base) · *girly* (her name on the icon, discovery made for her) · *relaxing* (no surprises later) · *fun* (Claude sees the app itself, so tuning the feel goes faster).

## Milestones
**M0 Seedling: Petal opens in the simulator.** PTL-4 → PTL-13 + PTL-14 (one sitting with you at the start) → PTL-8 → PTL-9 → PTL-10.
- Your check: run `bash scripts/run-sim.sh`. A soft dawn sky fills the screen; switch the simulator to dark mode and it turns to Moonlight. The name you picked sits under the icon without being cut off. Claude shows you a screenshot it took itself.

**M1 First Bloom: one command says a change is safe.** PTL-11 → PTL-7 → PTL-167 → PTL-15.
- Your check: run `bash scripts/qa.sh` and every line shows ✓ or skipped. Look at the Dawn and Moonlight snapshot images, and read the review summary. After you say "push", the tracker is on GitHub.

Blockers: PTL-8 ← 4 · PTL-9 ← 8 · PTL-10 ← 4, 8 · PTL-11 ← 8 · PTL-7 ← 8, 11 · PTL-167 ← 7.

## Decisions
- PTL-12 is canceled. The web app replaced the feel prototype, and "what she loves and what bugs her in the web app" joins PTL-13's questions. (Your call.)
- Name: a shortlist first, you pick. Bundle id `com.brodyjanzen.petal`. (Your call.)
- Tracker backup: a second private GitHub repo, pushed only when you say so. (Your call.)
- PTL-167 reviews the tracker tool and the engine only. The finished web app is left alone. (Your call.)
- The app shell starts a small PetalKit with just the two skies (Dawn, Moonlight). Rejected: pulling the design system's full token ticket (PTL-33) in here. That's the art director's work and blocks nothing here.
- Only SudokuEngine and PetalKit get linked now. Audio, Progression and World arrive with their projects, since empty packages are just clutter.
- SwiftLint is the only lint, tuned to our style, so short maths names like `r` and `c` pass. 460 of today's 488 lint errors are exactly that. Rejected: a formatter, which would mean about 3,800 indentation changes across the engine for nothing she'd notice. PTL-4 drops `swiftformat`.
- The gate checks the web app only when `web/` changed, since it's finished. That keeps the gate fast.
- The tickets name an "iPhone 17 Pro" simulator, but Xcode 27.3 has no such simulator. The default becomes the one closest to her phone (from PTL-13), and you can change it.

## Shared pieces
- **PetalKit seed + sky tokens (PTL-8).** PTL-11 adds snapshots to it. PTL-33 later grows the full tokens on top (I'll note this on PTL-33).
- **Default simulator + `scripts/app-test.sh` (PTL-8).** PTL-9 and PTL-7 call them. PTL-13's answer sets the default.
- **`.swiftlint.yml` (PTL-7).** PTL-167's fixes pass under it.
- **`App/Personal/Secrets.example.json` shape (PTL-13).** The secrets project builds the loader later.

## Tickets
### PTL-4 — Close out the toolchain
Already in place: Xcode 27.3, the iOS 27.3 simulator, xcodegen and SwiftLint, and the engine passes 92/92 with full Xcode. Left to do: record the versions on the ticket, add a devlog entry, and update the acceptance criteria to match (no swiftformat, no sudo). **Touches:** docs/devlog.md. **Checks:** the version commands, `swift-test.sh`.

### PTL-13 — Player One discovery (now also covers the web-app learnings)
Questions in chat at M0's start:
- her phone model and iOS version
- her current sudoku app, difficulty, and when and where she plays
- sound on or off
- what she loves and what bugs her in the web app

Non-personal answers go on the ticket and into vision.md and brief.md. Personal material goes only into the gitignored `Secrets.local.json`, following a new `Secrets.example.json` (keys only). **Touches:** App/Personal/Secrets.example.json, docs/vision.md, design/brief.md. **Checks:** `git check-ignore`, and the iOS 26 target is no newer than her iOS. **Calm risk:** personal content reaching git, so the diff is checked before the commit.

### PTL-14 — Real name & bundle id
The 6–10 name shortlist comes in chat only; names inspired by her never go in the tracker or git. You pick. If you haven't picked by build time, it ships as "Petal" and your pick becomes a one-line change at the check. **Touches:** App/project.yml, InfoPlist.xcstrings. **Checks:** a home-screen screenshot, name not cut off.

### PTL-8 — App shell
What gets built:
- XcodeGen `App/project.yml`: iOS 26, Swift 6 strict concurrency, simulator only (signing waits for the ship project), and a PetalTests target that uses Swift Testing.
- The app opens on the Dawn sky, wordless, with Moonlight in dark mode. It generates one puzzle off the main thread to prove the engine is wired in, and a test asserts it.
- Both String Catalogs from day one, plus a `#Preview` for PTL-10.

**Design source:** brief.md § Colours (Blossom sky), matching `web/src/styles.css`. **Touches:** App/, Packages/PetalKit/ (new), scripts/env.sh, scripts/app-test.sh, local-dev.md, architecture.md. **Checks:** app-test.sh output, a simulator screenshot (read in both themes), and a build from a fresh clone.

### PTL-9 — Simulator scripts
- `run-sim.sh [sim]` boots, builds, installs and launches.
- `shoot.sh <name> [--dark]` saves `out/screens/<name>.png`.
- Missing Xcode or a missing simulator gives a friendly fix-it message and a non-zero exit.

**Touches:** scripts/run-sim.sh, scripts/shoot.sh, local-dev.md. **Checks:** both scripts from cold, the PNG read, and a Command Line Tools-only run.

### PTL-10 — MCP connectors
You install them before M0. In the run, Claude launches the app, taps it and takes a screenshot through MobileBuildMCP, and renders the preview through Xcode's bridge. The steps that actually worked go into local-dev.md and the devlog. **Touches:** docs only.

### PTL-11 — Snapshot harness
A test-only `PetalSnapshot` target inside PetalKit (never shipped in the app). It renders a view at a given size and theme to `out/snapshots/`, and can compare against a committed reference with a small tolerance. `PETAL_RECORD_SNAPSHOTS=1` re-records the references. The first specimen is the sky in both themes at 393×852. **Touches:** Packages/PetalKit/, architecture.md § Testing layers. **Checks:** both PNGs read; a changed token makes the diff fail, and reverting it makes it pass.

### PTL-7 — QA gate & calm guard
`qa.sh` runs, in order:
1. tk validate
2. tk tests
3. Swift packages
4. SwiftLint (errors fail the gate, warnings only show)
5. app-test.sh
6. check-calm.sh
7. the web check, only if `web/` changed

It ends with a ✓/✗/skipped summary. `check-calm.sh` fails on:
- an on-screen text literal missing from the committed String Catalog, or `Text(verbatim:)`
- raw colours outside PetalKit
- stress words

Intentional exceptions go in an allowlist, each with a reason. **Touches:** scripts/qa.sh, check-calm.sh, calm-allowlist.txt, .swiftlint.yml, Workflow.md § The gate, local-dev.md. **Checks:** the five QA points, using scratch files that are removed afterwards.

### PTL-167 — Review the kickoff code (now narrower)
`/code-review` over `tools/tk` and `Packages/SudokuEngine` (about 5,800 lines), plus `/security-review` of the tracker's local board (`tk serve`). Small findings are fixed in this milestone, each with a test that fails before the fix. Engine fixes keep the soundness property. Bigger findings become Backlog tickets. **Touches:** only where findings land. **Checks:** qa.sh green.

### PTL-15 — Tracker backup
In the run: check that no secrets file is tracked in either repo, and update local-dev.md and ADR 0002. Adding the remote and pushing happen in chat, only when you say "push" (never inside a command). The ticket stays open until the push is done.

## Before the build — Brody
- **Before M0:**
  - Install the two MCP connectors. After you approve, I'll give you exact commands I've checked first (local-dev.md's install line doesn't match the tap that's installed). Then start a fresh session, because new connectors only load when a session starts.
  - Have her iPhone model and iOS version handy (Settings → General → About).
- **Before M1:** create an empty private GitHub repo for the tracker (e.g. `petal-tracker`).

## Risks
- Mac snapshots aren't pixel-identical to the iPhone. They catch changes, not the final look; simulator screenshots stay the look check.
- A macOS or Xcode update can shift snapshot pixels. When that happens, the references are re-recorded on purpose, and the tolerance is never quietly loosened.
- Review findings could outgrow the milestone. Those become Backlog tickets rather than growing the milestone.
