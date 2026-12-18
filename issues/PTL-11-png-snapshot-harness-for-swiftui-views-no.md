---
id: PTL-11
title: "PNG snapshot harness for SwiftUI views (no simulator needed)"
status: Todo
priority: high
project: foundations
milestone: M1 First Bloom
labels: [infra, design]
assignee: ios-engineer
estimate: 3
parent: null
blocked_by: [PTL-8]
branch: null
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

_Plan via /ticket-plan._

## Activity

- 2026-11-02 19:52 · claude · created in Todo
- 2026-12-18 16:48 · claude · milestone: M0 Seedling → M1 First Bloom
- 2026-12-18 16:48 · claude · blocked_by: +PTL-8
