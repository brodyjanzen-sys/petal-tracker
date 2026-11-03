---
id: PTL-2
title: "Competitive research & feature-parity matrix"
status: Done
priority: high
project: foundations
milestone: M0 Seedling
labels: [docs, parity]
assignee: game-designer
estimate: 3
parent: null
blocked_by: []
branch: null
created: 2026-11-02
updated: 2026-11-02
---

## User story

As the game designer, I want a clear picture of what the best sudoku apps do — and what they get wrong — so that Petal matches what players expect and spends its magic where no one else does.

## Acceptance criteria

- [ ] `docs/research/competitive-analysis.md` covers at least eight apps (for example Good Sudoku, Sudoku.com, NYT Games Sudoku, Logic Wiz, Cracking the Cryptic's apps, Brainium Sudoku, Sudoku Quest, Andoku) with strengths, weaknesses, monetisation and tone
- [ ] `docs/research/feature-parity.md` is a features × apps matrix with Petal's call for each row (must / should / later / never) and the project it belongs to
- [ ] `docs/research/inspiration.md` collects references beyond sudoku (Monument Valley, Alto's Odyssey, Neko Atsume, Animal Crossing, Tiny Glade, …) and what to borrow from each
- [ ] Every "must" row maps to an existing project slug and, where actionable, a follow-up issue
- [ ] Differentiators are called out explicitly, and their follow-up issues carry the `differentiator` label
- [ ] The research respects the Calm Contract: no timers as pressure, no ads, no guilt mechanics in Petal's column

## QA test points

- Every project named in the parity matrix exists (`scripts/tk projects`).
- Spot-check three claims about competitors against their App Store pages.
- The "never" column reads as values, not just scope — Brody agrees with it.
- Follow-up issues created with `scripts/tk new` pass `scripts/tk validate`.

## Plan

### Approach
Study the leading apps through their App Store listings, reviews, release notes and gameplay videos, then write three documents. The parity matrix is the deliverable that drives the backlog: rows are features (input modes, notes, hints, difficulty, daily, events, stats, themes, sound, accessibility, sync, monetisation), columns are apps, and the last column is Petal's call plus the target project.

### Files / areas
- `docs/research/competitive-analysis.md`
- `docs/research/feature-parity.md`
- `docs/research/inspiration.md`
- Follow-up issues via `scripts/tk new … --status Backlog`

### Branch
`docs/ptl-2-competitive-research`

### QA
Cross-check matrix project slugs against `scripts/tk projects`; `scripts/tk validate` after creating follow-ups; Brody reviews the "never" column.

### Vibe check
Fun and girly: we borrow what makes the best apps delightful and leave behind anything that pressures her.

## Activity

- 2026-11-02 19:38 · brody · created in In Progress
- 2026-11-02 19:38 · game-designer · plan written
- 2026-11-02 19:46 · brody · milestone: Research → M0 Seedling
- 2026-11-02 21:08 · claude · comment: Merged to staging as 85f8169 (Brody: 'commit and merge them all').
- 2026-11-02 21:08 · claude · status: In Progress → Done
