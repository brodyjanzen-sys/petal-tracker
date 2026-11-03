---
id: PTL-169
title: "Three modes, three little worlds: wonder in Today, Journey & Quiet Play"
status: Done
priority: urgent
project: web
milestone: M0 Seedling
labels: [ui, ux, motion, audio, delight, playtest]
assignee: art-director
estimate: 8
parent: null
blocked_by: []
branch: null
created: 2026-11-02
updated: 2026-11-02
---

## User story

As Player One, I want Today's Bloom, the Journey and Quiet Play to each feel like their own little world, so I know at a glance what each one is — and opening them feels wondrous.

## Acceptance criteria

- [ ] Each mode has a distinct visual identity, entrance and sound (Today = sun & today's flower; Journey = the path & the Isle; Quiet = the leaf & a free choice)
- [ ] Journey opens a path on the Isle: 9 stepping stones, the current one alive, solved ones blooming; solving returns to the path and restores a piece of the Isle
- [ ] Today's Bloom shows a unique flower for the date; solving plants it in the garden
- [ ] The three choices are understandable on first sight (at most one soft word each)
- [ ] Reduce Motion paths; smooth on iPhone; still fully offline

## QA test points

- Chrome screenshots at phone size: home, each mode's entrance, Journey path at stone 1 / 5 / 9, Today's flower before/after solve; no console errors; tests/typecheck/build green.
- Device playtest by Brody.
- Vibe: girly · chill · relaxing · fun — wonder and artistic excitement

## Plan

_No plan yet._

## Activity

- 2026-11-02 21:35 · claude · created in In Progress
- 2026-11-02 21:35 · claude · comment: Brody (2026-11-02): 'make it more intuitive the difference between the two buttons/modes. explore a sense of wonder and artistic excitement' — after noticing Today's Bloom and Journey felt identical.
- 2026-11-02 22:03 · art-director · comment: Built (uncommitted, web/ only). Home IS the world now: worldSvg (src/ui/world.ts) = the Isle + the sunlit isle (today's own flower, src/ui/flowers.ts — deterministic per date, 4 tests) + the meadow isle (Quiet Play) + the Journey path (9 stones → gate) under a pearly mist. Modes are camera moves, not menus: Journey = hush + light motes + wisps + far-isle parallax + light-wash, then the path wakes stone by stone while the stones sing the motif; Today = camera to the sunlit isle, bud unfurls in its beam, petals sweep into the board; Play = camera to the meadow + flower tier picker (1→5 petals). Returning: Journey stone blooms (solved stones stay glowing), the path sings, one restore beat returns (mist clears there, colour washes back, a bell joins the ambience via music.setWorld), firefly hops on with a light trail; stone 9 opens the gate → chapter name reveal → path resets with a hue shift. Today: flower opens on its isle and is planted in the garden (garden shows each day's own flower). Boards wear their place (gold rim + today's flower seal / lavender rim + firefly seal / mint + leaf) with distinct entrances. Captions 'today · journey · play'. Wonder: touching the sky swirls petals + a note; rare shooting stars at night. Also fixed: Isle art used undefined --petal-gold (black dots/flag). Verified in Chrome at 390×844 (dawn + moonlight): home, dive mid/after, arrival at stone 5 (3 frames), gate finale + chapter reset, today unfurl + daily board, meadow + tier sheet, plant, journey back-routing; no console errors; bun test 40/40; typecheck clean. Not verified: prefers-reduced-motion visually (couldn't emulate; RM paths are in CSS/JS); real-device feel/sound.
- 2026-11-02 22:22 · claude · comment: Committed (Brody: 'yes') as dd3e92e on feat/ptl-169-world-modes (40/40 tests in a clean copy). On the private test link https://preview.petal-bloom-1g8.pages.dev for Brody's Android; production untouched. Next: Brody tries it → merge to staging → release.
- 2026-11-02 22:55 · claude · comment: Released in web v0.2.0 (Brody: 'release', 2026-11-02): staging a4b5944 → main 5108eee, tag v0.2.0, live at https://petal-bloom-1g8.pages.dev (verified: update arrives on second open, no console errors).
- 2026-11-02 22:55 · claude · status: In Progress → Done
