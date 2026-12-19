---
id: PTL-11
title: "PNG snapshot harness for SwiftUI views (no simulator needed)"
status: QA
priority: high
project: foundations
milestone: M1 First Bloom
labels: [infra, design]
assignee: ios-engineer
estimate: 3
parent: null
blocked_by: [PTL-8]
branch: milestone/foundations-m1
created: 2026-11-02
updated: 2026-12-18
---

## User story

As Claude, I want to render any PetalKit or PetalWorld view to a PNG on macOS, so visual work can be checked against Claude Design handoffs before Xcode or a simulator is involved.

## Acceptance criteria

- [ ] A small snapshot helper renders a SwiftUI view at given sizes/themes to `out/snapshots/*.png` via `ImageRenderer` (verified working under Command Line Tools)
- [ ] Works through `scripts/swift-test.sh` (a test or executable target in PetalKit)
- [ ] Optional pixel-diff against a stored reference with a tolerance
- [ ] Documented in `docs/architecture.md` § Testing layers

## QA test points

- Render a sample view in Dawn and Moonlight at 393×852; Read both PNGs.
- Change a token colour → the diff check flags it; revert → passes.
- Vibe: chill

## Plan

**Milestone:** M1 First Bloom, ticket 1. Blocked by PTL-8 (the PetalKit seed).

**Approach.** A test-only `PetalSnapshot` library target inside the PetalKit package, never linked into the app (PetalWorld's tests can use it later). `snapshot(view, name:, size:, theme:)` renders with `ImageRenderer` on the main actor at the given scale and writes a PNG via ImageIO to `out/snapshots/<name>.png`. An optional `compare(to:)` checks a committed reference in `Packages/PetalKit/Tests/PetalKitTests/References/` with a small tolerance (each channel within 2/255 on at least 99.9% of pixels) and writes a diff PNG on failure. `PETAL_RECORD_SNAPSHOTS=1 bash scripts/swift-test.sh PetalKit` re-records. First specimen: `SkyBackground` at 393×852 in Dawn and Moonlight, with references. Documented in `docs/architecture.md` § Testing layers, including the note that a macOS update can shift pixels (re-record on purpose, never loosen the tolerance).

**Touches:** `Packages/PetalKit/Package.swift`, `Packages/PetalKit/Sources/PetalSnapshot/` (new), `Packages/PetalKit/Tests/PetalKitTests/` (+ `References/`), `docs/architecture.md`.
**Tests & screenshots:** `bash scripts/swift-test.sh PetalKit`; both PNGs read; temporarily changing a sky token makes the comparison fail, reverting makes it pass (shown, then reverted).
**`playtest`:** no. **Calm risks:** none. **Vibe check:** chill, visual changes are caught before anyone sees them.

Part of the foundations master plan: tracker/plans/foundations.md

## Activity

- 2026-11-02 19:52 · claude · created in Todo
- 2026-12-18 16:48 · claude · milestone: M0 Seedling → M1 First Bloom
- 2026-12-18 16:48 · claude · blocked_by: +PTL-8
- 2026-12-18 16:49 · claude · plan revised
- 2026-12-18 16:49 · claude · status: Todo → Awaiting Approval
- 2026-12-18 16:49 · brody · status: Awaiting Approval → Ready for Development
- 2026-12-18 16:49 · brody · comment: approved in chat — master plan
- 2026-12-18 22:57 · claude · status: Ready for Development → In Progress
- 2026-12-18 22:57 · claude · branch: none → milestone/foundations-m1
- 2026-12-18 23:01 · claude · comment: Built on milestone/foundations-m1 (51cd29b). PetalSnapshot renders at 3x to out/snapshots/, compares to References/ (2/255 on 99.9% of pixels), writes a .diff.png on mismatch. Checks: 8/8 PetalKit tests with Xcode and with Command Line Tools only; changing Dawn's middle token failed with '2158112 of 3013524 pixels (71.6%) differ… largest 10/255', reverting passed. Small drift fixed in place: PetalKit's #Preview blocks (from PTL-8) needed Xcode's macro plugin and broke the CLT build, so they're PreviewProvider now (the app's own #Preview stays).
- 2026-12-18 23:21 · claude · status: In Progress → QA
- 2026-12-18 23:21 · claude · comment: built on milestone/foundations-m1
