---
id: PTL-13
title: "Player One discovery: her phone, habits, favourites & dates"
status: Ready to Merge
priority: high
project: foundations
milestone: M0 Seedling
labels: [human, docs]
assignee: brody
estimate: 1
parent: null
blocked_by: []
branch: milestone/foundations-m0
created: 2026-11-02
updated: 2026-12-18
---

## User story

As Brody, I want to answer a short questionnaire about her, so Petal can be designed for her specifically — difficulty, colours, flowers, music, and the dates that matter.

## Acceptance criteria

- [ ] Her iPhone model and iOS version recorded here (sets the deployment target and whether on-device AI is possible)
- [ ] Current sudoku app, usual difficulty, when/where she plays, sound on or off — recorded here
- [ ] What she loves and what bugs her in the web app (v0.4.0), and whether she plays it with sound — recorded here (folded in from PTL-12, canceled 2026-12-18)
- [ ] `App/Personal/Secrets.example.json` gives the shape of the personal file (keys only, no values)
- [ ] Personal material (names, dates, songs, inside jokes, notes) goes only into `App/Personal/Secrets.local.json`, never this ticket
- [ ] Vision and design brief updated with the non-personal findings

## QA test points

- `git check-ignore App/Personal/Secrets.local.json` confirms the personal file is ignored.
- Deployment target in `App/project.yml` (iOS 26) is no newer than her iOS version; the default simulator in `scripts/env.sh` matches her phone's screen.
- Vibe: girly (personal, made for her)

## Plan

**Milestone:** M0 Seedling, ticket 2, asked in the same sitting as PTL-14 at the run's start (no blockers).

**Approach.** One chat sitting with Brody (AskUserQuestion where it helps): her iPhone model and iOS version; her current sudoku app, usual difficulty, when and where she plays, sound on or off; what she loves and what bugs her in the web app v0.4.0 and whether she plays it with sound (folded in from PTL-12). Non-personal answers go on this ticket and into `docs/vision.md` (§ Known), `design/brief.md` and, for sound habits, `docs/game-design/audio.md`. Personal material (names, dates, songs, notes) goes only into the gitignored `App/Personal/Secrets.local.json`. This ticket creates its shape, `App/Personal/Secrets.example.json` (keys from `docs/game-design/secrets.md`, empty values). Her model sets the default simulator in `scripts/env.sh` (built by PTL-8); her iOS version confirms the iOS 26 target.

**Touches:** `App/Personal/Secrets.example.json` (new), `docs/vision.md`, `design/brief.md`, `docs/game-design/audio.md`.
**Tests:** `git check-ignore App/Personal/Secrets.local.json`; `git diff --cached` read before the commit for any personal content; deployment target ≤ her iOS.
**`playtest`:** no. **Calm risks:** personal content reaching git or the tracker. **Vibe check:** girly, Petal made for her specifically.

Part of the foundations master plan: tracker/plans/foundations.md

## Activity

- 2026-11-02 19:52 · claude · created in Todo
- 2026-12-18 16:48 · claude · milestone: M1 First Bloom → M0 Seedling
- 2026-12-18 16:49 · claude · plan revised
- 2026-12-18 16:49 · claude · status: Todo → Awaiting Approval
- 2026-12-18 16:49 · brody · status: Awaiting Approval → Ready for Development
- 2026-12-18 16:49 · brody · comment: approved in chat — master plan
- 2026-12-18 22:41 · claude · status: Ready for Development → In Progress
- 2026-12-18 22:41 · claude · branch: none → milestone/foundations-m0
- 2026-12-18 22:42 · claude · comment: Answers (Brody, in chat 2026-12-18): iPhone 15 Pro on iOS 27.x (6.1", 393×852 pt) → iOS 26 target fits; default simulator becomes an iPhone 15 Pro on iOS 27.3 (exact match). Plays at Medium. Sound on. Still open (Brody skipped for now): the sudoku app she used before, when/where she plays, what she loves and what bugs her in the web app. Added App/Personal/Secrets.example.json (keys only; Secrets.local.json confirmed gitignored via git check-ignore). Findings recorded in docs/vision.md § Who it's for, design/brief.md (her screen), docs/game-design/audio.md §1. No personal content in git or here.
- 2026-12-18 22:52 · claude · status: In Progress → QA
- 2026-12-18 22:52 · claude · comment: built on milestone/foundations-m0
- 2026-12-18 22:56 · claude · comment: merged into project/foundations as 60428ad
- 2026-12-18 22:56 · claude · status: QA → Ready to Merge
