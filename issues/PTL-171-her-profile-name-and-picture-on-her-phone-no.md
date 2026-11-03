---
id: PTL-171
title: "Her profile: name & picture (on her phone, no sign-up)"
status: Done
priority: urgent
project: web
milestone: M0 Seedling
labels: [feature, delight, playtest]
assignee: ios-engineer
estimate: 3
parent: null
blocked_by: []
branch: feat/ptl-171-tutorial-profile
created: 2026-11-02
updated: 2026-11-02
---

## User story

As Player One, I want Petal to know my name and show my picture, so it feels like mine.

## Acceptance criteria

- [ ] Name (≤ 20 chars) + photo from gallery/camera (square crop + zoom, downscaled to 256 px) or one of six illustrated avatars
- [ ] Stored only on her phone (and in the backup file); no sign-up, password or upload
- [ ] Her picture sits in the Bloom flower's centre; time-aware greeting on the Isle; "{name}'s garden"; "For you, {name}" on gifts
- [ ] Editable from Settings → "You"
- [ ] Works with no name/picture set (graceful defaults)

## QA test points

- Chrome (Android-sized): set name + photo, reload → persists; export/import backup round-trips the profile; greeting text at morning/evening/late night.
- Brody tries the photo picker on his Android; Player One on her iPhone.
- Vibe: girly · fun — it's hers

## Plan

_No plan yet._

## Activity

- 2026-11-02 21:41 · claude · created in Todo
- 2026-11-02 21:41 · claude · comment: Brody (2026-11-02): "She's going to need a full tutorial, she'll have a lot of questions about how it works. also can you let her have an account with a name and profile pic?" Spec: docs/game-design/tutorial.md.
- 2026-11-02 22:25 · claude · status: Todo → In Progress
- 2026-11-02 22:25 · claude · branch: none → feat/ptl-171-tutorial-profile
- 2026-11-02 22:25 · claude · comment: Brody (2026-11-02): 'start the tutorial and profile now'. Built in a separate worktree on feat/ptl-171-tutorial-profile (from dd3e92e) because the Rush (PTL-185) is concurrently editing web/ in the main checkout.
- 2026-11-02 22:48 · game-designer · comment: Built on feat/ptl-171-tutorial-profile (14e71cd, d06137e, 58d39d0). Name + photo (on-device crop → 256 px JPEG, ~6 KB) or six pastel avatars; her picture in every Bloom flower; time-aware greeting; '{name}'s garden'; 'For you, {name}'; Settings → You. Verified in Chrome: set name/photo/avatar, reload persists, backup restore round-trip keeps profile. 53/53 tests, typecheck clean.
- 2026-11-02 22:51 · claude · comment: Combined on feat/web-batch-2 @ e5d7a3b (Rush + Android fit + tutorial/profile/guide; clean merge). Lead check: 71/71 tests, typecheck clean, build ok; phone-frame 290×640: document = viewport, tutorial hello renders. On the test link https://preview.petal-bloom-1g8.pages.dev. Her link untouched.
- 2026-11-02 22:55 · claude · comment: Released in web v0.2.0 (Brody: 'release', 2026-11-02): staging a4b5944 → main 5108eee, tag v0.2.0, live at https://petal-bloom-1g8.pages.dev (verified: update arrives on second open, no console errors).
- 2026-11-02 22:55 · claude · status: In Progress → Done
