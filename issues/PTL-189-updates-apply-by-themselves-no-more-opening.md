---
id: PTL-189
title: "Updates apply by themselves (no more opening twice)"
status: Todo
priority: high
project: web
milestone: M1 First Bloom
labels: [ux, infra]
assignee: ios-engineer
estimate: 2
parent: null
blocked_by: []
branch: null
created: 2026-11-02
updated: 2026-11-02
---

## User story

As Player One, I want new versions of Petal to just appear — without having to close and reopen it twice.

## Acceptance criteria

- [ ] When a new version has downloaded, Petal switches to it at a gentle moment (on the Isle, or right after a bloom — never mid-thought on a board), preserving her exact place via the resume-on-restart logic
- [ ] Optional soft cue from Petal the guide ("something new bloomed") — no blocking dialog
- [ ] Works offline (no update → nothing happens); never loops

## QA test points

- Chrome: deploy v-next to the preview link while a v-current tab is open → switches at the next safe moment, resumes the board; no reload loop.
- Vibe: chill

## Plan

_No plan yet._

## Activity

- 2026-11-02 23:27 · claude · created in Todo
- 2026-11-02 23:27 · claude · comment: Brody (2026-11-02): 'open twice?' — the service worker serves the cached shell first; updates land on the second open. Now that resume-on-restart exists (PTL-188), an automatic switch at a safe moment can be seamless.
