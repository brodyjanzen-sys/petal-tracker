---
id: PTL-3
title: "Design direction & Claude Design prompt pack"
status: Done
priority: high
project: design-system
milestone: M0 Seedling
labels: [design, docs]
assignee: art-director
estimate: 3
parent: null
blocked_by: []
branch: null
created: 2026-11-02
updated: 2026-11-02
---

## User story

As the art director, I want a written design direction and a pack of ready-to-use Claude Design prompts, so that every screen, palette and animation we explore feels like the same calm, blooming world — and Brody can generate options without being a designer.

## Acceptance criteria

- [ ] `design/brief.md` defines the feeling (girly, chill, relaxing, fun), the audience of one, principles, and anti-goals (no pressure, no clutter, no stress words)
- [ ] Palette directions for light, dark and at least two seasonal themes, with contrast notes for digits on the grid
- [ ] Typography direction, including custom numerals for the grid and the minimal-text rule
- [ ] Motion and haptics principles: the breathing grid, easing curves, the victory bloom, haptic pairings
- [ ] `design/prompts/` has prompts for at least the app icon, the board (light and dark), the victory bloom, the journey map, settings and onboarding
- [ ] Each prompt states the brief, constraints, deliverable format, and how results come back (`design/handoffs/<date>-<name>/`)
- [ ] Brody has reviewed the brief and picked a palette direction (recorded as a comment on this issue)

## QA test points

- Paste two prompts into Claude Design as-is: the results are on-brand without extra explanation.
- Digit-on-cell contrast meets WCAG AA in every palette.
- No prompt asks for text-heavy UI, timers or scores.
- The brief names the String Catalog and the design-system package as the only homes for copy and colours.

## Plan

### Approach
Start from the feeling — a quiet garden at dawn, pastel and soft — and derive concrete rules. Write the brief first, then derive the prompt pack from it so every prompt quotes the same vocabulary. Each prompt is a template: a short fixed preamble (brief summary + constraints) followed by a per-surface ask and the expected handoff format.

### Files / areas
- `design/brief.md`
- `design/prompts/*.md` — one per surface: app icon, board, victory bloom, journey map, settings, onboarding
- `design/README.md` — how handoffs flow into `design/handoffs/`
- Later: tokens move into the design-system package (follow-up issue)

### Branch
`docs/ptl-3-design-direction`

### QA
Dry-run two prompts in Claude Design; check palette contrast; Brody picks a direction and that choice becomes follow-up token issues.

### Vibe check
Girly and relaxing by construction: the brief is where those words become colours, curves and sounds.

## Activity

- 2026-11-02 19:38 · brody · created in In Progress
- 2026-11-02 19:38 · art-director · plan written
- 2026-11-02 19:46 · brody · milestone: Direction → M0 Seedling
- 2026-11-02 21:08 · claude · comment: Merged to staging as 1c8154a (Brody: 'commit and merge them all'). Brief + prompt pack + v0 Claude Design handoff + feel prototype. Mockup review continues in PTL-32.
- 2026-11-02 21:08 · claude · status: In Progress → Done
