---
id: PTL-13
title: "Player One discovery: her phone, habits, favourites & dates"
status: Todo
priority: high
project: foundations
milestone: M1 First Bloom
labels: [human, docs]
assignee: brody
estimate: 1
parent: null
blocked_by: []
branch: null
created: 2026-11-02
updated: 2026-11-02
---

## User story

As Brody, I want to answer a short questionnaire about her, so Petal can be designed for her specifically — difficulty, colours, flowers, music, and the dates that matter.

## Acceptance criteria

- [ ] Her iPhone model and iOS version recorded here (sets the deployment target and whether on-device AI is possible)
- [ ] Current sudoku app, usual difficulty, when/where she plays, sound on or off — recorded here
- [ ] Personal material (names, dates, songs, inside jokes, notes) goes only into `App/Personal/Secrets.local.json`, never this ticket
- [ ] Vision and design brief updated with the non-personal findings

## QA test points

- `git check-ignore App/Personal/Secrets.local.json` confirms the personal file is ignored.
- Deployment target in `App/project.yml` matches her iOS version.
- Vibe: girly (personal, made for her)

## Plan

_Plan via /ticket-plan._

## Activity

- 2026-11-02 19:52 · claude · created in Todo
