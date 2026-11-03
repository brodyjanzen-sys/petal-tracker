---
id: PTL-59
title: "Number pad pebbles: remaining dots, flower when complete, size options"
status: Todo
priority: urgent
project: board
milestone: M1 First Bloom
labels: [ui]
assignee: ios-engineer
estimate: 3
parent: null
blocked_by: [PTL-57, PTL-34]
branch: null
created: 2026-11-02
updated: 2026-11-02
---

## User story

As Player One, I want big, soft number pebbles that show how many of each digit are left with tiny dots, and turn into a flower when a digit is done.

## Acceptance criteria

- [ ] Nine round pebbles in one row, dots for remaining count (no numbers)
- [ ] Completed digit becomes a tiny flower (with its chime/haptic hooks)
- [ ] Keypad size options (regular / large)

## QA test points

- Screenshots: start, mid-game, one digit complete, large size.
- Parity: BI-08
- Vibe: girly

## Plan

_Plan via /ticket-plan._

## Activity

- 2026-11-02 19:52 · claude · created in Todo
- 2026-11-02 21:45 · claude · comment: Design change (Brody 2026-11-02): no remaining-count dots — a colour fill rising with placed/9, bolder + glow at 1–2 left, flower when done (PTL-174).
