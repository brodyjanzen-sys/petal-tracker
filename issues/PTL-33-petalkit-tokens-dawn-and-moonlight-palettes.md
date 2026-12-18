---
id: PTL-33
title: "PetalKit tokens: Dawn & Moonlight palettes, type, radii, glows, springs"
status: Todo
priority: urgent
project: design-system
milestone: M1 First Bloom
labels: [design, ui]
assignee: art-director
estimate: 3
parent: null
blocked_by: []
branch: null
created: 2026-11-02
updated: 2026-12-18
---

## User story

As the team, we want every colour, font, radius, glow and spring to come from one package, so Petal looks consistent and themes are just data.

## Acceptance criteria

- [ ] `Packages/PetalKit` with token types for palette, type scale (SF Pro Rounded + bundled Fraunces), spacing, radii, shadows/glows, springs
- [ ] Dawn and Moonlight themes from `design/brief.md` / the approved handoff; automatic light/dark following the system
- [ ] Contrast checks in tests: givens ≥4.5:1, her digits ≥4.5:1, notes ≥3:1 on their surfaces
- [ ] Snapshot of a token specimen view in both themes

## QA test points

- `swift-test.sh PetalKit` passes incl. contrast tests — show output.
- Specimen PNGs (Dawn/Moonlight) Read and compared with the brief.
- Parity: PE-02
- Vibe: girly

## Plan

_Plan via /ticket-plan._

## Activity

- 2026-11-02 19:52 · claude · created in Todo
- 2026-12-18 16:49 · claude · comment: Heads-up from the foundations master plan: PTL-8 creates a seed Packages/PetalKit with only the Dawn and Moonlight sky tokens, a SkyBackground view and system light/dark theming; PTL-11 adds a test-only PetalSnapshot target to it. This ticket grows that seed into the full token set rather than creating the package. See tracker/plans/foundations.md § Shared pieces.
