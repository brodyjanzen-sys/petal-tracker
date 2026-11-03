---
id: PTL-173
title: "\"How Petal works\" guide + first-time tips"
status: Done
priority: high
project: web
milestone: M0 Seedling
labels: [ux, docs, feature]
assignee: game-designer
estimate: 3
parent: null
blocked_by: [PTL-172]
branch: feat/ptl-171-tutorial-profile
created: 2026-11-02
updated: 2026-11-02
---

## User story

As Player One, when I wonder "what does this do?", I want a gentle guide that answers my question in a sentence or two, with a picture.

## Acceptance criteria

- [ ] Settings → "How Petal works": the 15 questions in docs/game-design/tutorial.md §3, each a small card with an illustration or mini animation
- [ ] "Replay the tutorial" entry
- [ ] First-time tips (once each, non-blocking bubbles): first Journey, first gift, first garden flower, first notes, first level-up, first new tier
- [ ] Copy reviewed for warmth and accuracy against the actual behaviour

## QA test points

- Chrome: open every card; each tip fires once and never again (persisted).
- Vibe: chill

## Plan

_No plan yet._

## Activity

- 2026-11-02 21:41 · claude · created in Todo
- 2026-11-02 21:41 · claude · blocked_by: +PTL-172
- 2026-11-02 21:41 · claude · comment: Brody (2026-11-02): "She's going to need a full tutorial, she'll have a lot of questions about how it works. also can you let her have an account with a name and profile pic?" Spec: docs/game-design/tutorial.md.
- 2026-11-02 22:25 · claude · status: Todo → In Progress
- 2026-11-02 22:25 · claude · branch: none → feat/ptl-171-tutorial-profile
- 2026-11-02 22:25 · claude · comment: Brody (2026-11-02): 'start the tutorial and profile now'. Built in a separate worktree on feat/ptl-171-tutorial-profile (from dd3e92e) because the Rush (PTL-185) is concurrently editing web/ in the main checkout.
- 2026-11-02 22:48 · game-designer · comment: Built on feat/ptl-171-tutorial-profile. 'How Petal works': 15 illustrated cards + Replay the tutorial; once-only tips (journey, notes, tier, gift, levelup, garden), queued one at a time, never during the tutorial. Verified each card renders and each tip fires once.
- 2026-11-02 22:51 · claude · comment: Combined on feat/web-batch-2 @ e5d7a3b (Rush + Android fit + tutorial/profile/guide; clean merge). Lead check: 71/71 tests, typecheck clean, build ok; phone-frame 290×640: document = viewport, tutorial hello renders. On the test link https://preview.petal-bloom-1g8.pages.dev. Her link untouched.
- 2026-11-02 22:55 · claude · comment: Released in web v0.2.0 (Brody: 'release', 2026-11-02): staging a4b5944 → main 5108eee, tag v0.2.0, live at https://petal-bloom-1g8.pages.dev (verified: update arrives on second open, no console errors).
- 2026-11-02 22:55 · claude · status: In Progress → Done
