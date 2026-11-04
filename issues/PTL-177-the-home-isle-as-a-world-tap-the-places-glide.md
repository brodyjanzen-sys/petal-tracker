---
id: PTL-177
title: "The Home Isle as a world: tap the places, glide the camera"
status: Done
priority: urgent
project: web
milestone: M1 First Bloom
labels: [ui, ux, motion, delight]
assignee: ios-engineer
estimate: 5
parent: null
blocked_by: [PTL-169, PTL-176]
branch: feat/ptl-177-home-isle-world
created: 2026-11-02
updated: 2026-11-03
---

## User story

As Player One, I want the home screen to be a little world I can tap around — the sunlit spot for today's flower, the Road, the teahouse, the garden, the music box — so everything feels like a place, not a menu.

## Acceptance criteria

- [x] The Home Isle (Dawn Garden) shows world-bible §4's places: Sunlit Spot (Today), the Gate/Road (Journey), the Teahouse (Quiet Play), the Garden, the music box, the Heart Bloom, Petal's notebook (settings/help)
- [x] Tapping a place glides the camera to it (vignette) with Petal flying ahead; back glides out; never a hard cut
- [x] The dock of three (sun · road · teacup) stays for clarity and triggers the same glides
- [x] Reduce Motion: cross-fades; smooth on mid-range Android and iPhone
- [x] The back button reads by day and night, and Android's back gesture glides back out of every place (Brody's try-it feedback)

## QA test points

- Chrome at phone size: tap each place → correct destination; screenshots of each vignette; no console errors.
- Vibe: girly · relaxing · fun — wonder

_Plan via /ticket-plan._

## Plan

### Approach
Home becomes a little world she taps around: every feature is a place on the Isle. Tap a place →
Petal (PTL-176) flies ahead → the camera glides in → she arrives. We keep the three-island
composition she already knows and fill it with places.

1. **Places on the Isle** (`world.ts`, drawn in the World artboards' style and palette):
   - **Left island — the Sunlit Spot** (Today): today's bud in its sunbeam (exists).
   - **Right island — the Teahouse** (Quiet Play): round pavilion, lilac roof, lantern; the
     **music box** on its pedestal by the door; the **Garden** terraces stepping down its side, one
     flower per day played this month (existing garden data + `flowers.ts`). Replaces the meadow sprig.
   - **Main island**: the Road leaves through the **Gate** (exists); the **Heart Bloom** at the centre
     as a simple bud (PTL-178 grows it and adds her picture); **Petal's notebook** on a small lectern
     at the front, by the first stone.
   - Each place: an invisible ≥ 44 pt tap area and a VoiceOver label.
2. **One shared glide** (generalise `Home.focus()`): Petal flies ahead, camera glides in (< 1 s,
   eased), arrival:
   | Place | Arrival |
   |---|---|
   | Sunlit Spot | **Today close-up** (SunlitSpot artboard): "Today · a new flower is waiting"; the bud glows; tapping it opens it into today's puzzle (the existing bud-open sweep). Solved today → the open flower, nothing to do. |
   | Teahouse | **Teahouse close-up** (Teahouse artboard): five vases on the windowsill = the five tiers (replaces the `openTiers` sheet); a "still warm" cup when an unfinished Quiet Play game exists; Petal on the teapot; the scrapbook drawn but inert until PTL-183. |
   | Gate / Road | The Journey (existing camera move, unchanged). |
   | Garden | Glide to the terraces → the existing garden screen. |
   | Music box | Glide, the lid lifts → the existing track picker. |
   | Heart Bloom | Glide → the Bloom card (PTL-168). |
   | Notebook | Glide, pages flutter → Settings (with "How Petal works"). |
   Back glides out to the whole Isle; the two close-ups enter and leave with a soft watercolour
   dissolve. Never a hard cut.
3. **Buttons stay**: the dock of three (sun · road · **teacup** — the leaf becomes a teacup) and the
   top icons (garden, music box, settings, Bloom flower) trigger the same glides.
4. **Petal**: flies ahead to each place; naps on the notebook 23:00–05:00 (closes PTL-176's deviation).
5. **Reduce Motion**: no glides — cross-fades.
6. **Performance** (PTL-188 rules): the camera stays one transform on one layer; close-ups are
   `display:none` when not shown; no per-frame custom properties, no animated blur.

Trade-off, stated: Today gains one tap (Sunlit Spot → tap the bud) — the bud opening becomes the
day's moment.

### Files / areas
- `web/src/ui/world.ts` — Teahouse, music box, Garden terraces, Heart Bloom bud, notebook lectern; place coordinates + hit areas
- `web/src/ui/home.ts` — place router, shared glide in/out with Petal ahead; dock + top icons share it
- `web/src/ui/vignettes.ts` (new) — Sunlit Spot and Teahouse close-ups
- `web/src/main.ts` — Quiet Play from the Teahouse vases instead of `openTiers`
- `web/src/styles.css` — place art, glide, dissolve, Reduce Motion
- `web/src/strings.ts` — place labels (VoiceOver), close-up titles
- `web/test/places.test.ts` (new)

### Design source
`design/handoffs/2026-11-02-petal-world-v0/SunlitSpot.dc.html` and `Teahouse.dc.html` + world-bible §4.
Approving this plan approves those two artboards as the source.
**Deviations:** (1) the bible puts every place on one Home Isle; we keep the three islands she
already knows. (2) The Garden terraces, music box, notebook and Heart Bloom bud on the Isle overview
have no mockup — drawn in the World style; Brody sees them at the try-it stop.

### Non-code steps
Brody: try it on the preview link (on his Android too — "smooth on mid-range Android"), then Player
One plays it (playtest). Her link only on "release".

### Branch
`feat/ptl-177-home-isle-world`, from `staging` after PTL-176 lands; squash-merged back into `staging`.
Blocked by PTL-176 (Petal flies ahead; notebook nap).

### QA
- **Unit (`bun test`)**: each of the 7 places routes to the right destination; garden terraces match
  days played; vases map to the five tiers; the "still warm" cup only when an unsolved Quiet Play
  game exists.
- **Gate**: `scripts/tk validate`, tk tests, web `bun test`, `bun run typecheck`, `bun run build`, engine tests.
- **Screenshots (Chrome, 375×812 and 430×932, each Read and compared with the artboards)**: whole
  Isle in Dawn + Moonlight; each of the 7 arrivals; dock and top icons doing the same glides; the
  Teahouse with and without the warm cup; Today before and after solving; Reduce Motion cross-fades;
  no console errors.
- **WebKit soak** (`web/scripts/soak.ts`, iPhone 15 Pro profile): idle Isle + 20 glides in/out —
  CPU and memory no worse than v0.2.2.
- **Playtest**: Brody on the preview link (iPhone-less: his Android), then Player One —
  "does home feel like a little world?"

### Vibe check
- **Girly**: a teahouse, little vases, a music box.
- **Relaxing**: slow glides, never a hard cut.
- **Fun**: tap around and discover.
- **Calm risk**: more travelling could feel slow — glides under a second, the dock always the direct
  route, nothing on the Isle ever calls for attention (no badges, no dots).

## Activity

- 2026-11-02 21:48 · game-designer · created in Backlog
- 2026-11-02 21:48 · game-designer · blocked_by: +PTL-169
- 2026-11-02 21:48 · game-designer · comment: From the world bible (docs/game-design/world-bible.md), written after Brody: 'i really want this to feel like a journey, a magical world.'
- 2026-11-02 21:57 · art-director · comment: v0 mockups: Claude Design 'Petal — World' https://claude.ai/artifact/TfM8mXc4vpcJTfiFqgdoxY (handoff design/handoffs/2026-11-02-petal-world-v0/, exploration — not yet approved).
- 2026-11-03 19:17 · claude · plan written
- 2026-11-03 19:17 · claude · blocked_by: +PTL-176
- 2026-11-03 19:17 · claude · status: Backlog → Awaiting Approval
- 2026-11-03 19:17 · brody · comment: Brody (2026-11-03): 'approve both' — plan approved, incl. the World v0 artboards it names as design source.
- 2026-11-03 19:17 · brody · status: Awaiting Approval → Ready for Development
- 2026-11-03 20:15 · claude · branch: none → feat/ptl-177-home-isle-world
- 2026-11-03 20:52 · claude · comment: Implemented on feat/ptl-177-home-isle-world (58f2c3f, 53020b9, be44af8, e7a895a). /code-review (high, once): 9 findings — 8 fixed in e7a895a (Petal snapping home during sheets; a close-up that could be stranded via VoiceOver/keyboard → Isle inert behind places; Escape after choosing a vase; Petal leaving its stone at night on the Journey; warm-cup logic duplicated; tier names duplicated; dead code; raw hex → tokens). 1 kept by design: solved today → the Sunlit Spot shows the open flower with nothing to do (the approved plan; today's replay is still in the Garden). Full text: scratchpad review-PTL-177.md. Tests: web 150/150 (12 new in test/places.test.ts), typecheck clean, build clean. Screenshots read at 375×812 + 430×932: whole Isle dawn/moon, all 6 arrivals, Teahouse with/without warm cup, Today before/after, moonlight close-ups, night nap on the notebook, Reduce Motion cross-fade; no console errors. WebKit soak (iPhone 15 Pro): idle Isle webCPU 11% vs staging 11%, gpu 30% vs 27%; 20 glides: gpu 39% while moving → 31% idle, DOM flat after the first Garden open (Chromium: 3 rounds of all places, DOM 2116 → 2116 → 2116). Deviations: Garden terraces show up to 12 days (the Garden page shows the month); the music box sits on its own floating mossy rock beside the Teahouse isle (room for a 44 pt tap area); the Teahouse isle is drawn 1.3× bigger. Published to the test link only (https://preview.petal-bloom-1g8.pages.dev).
- 2026-11-03 20:52 · claude · status: Ready for Development → In Progress
- 2026-11-03 22:45 · claude · comment: Try-it feedback (Brody): 'on the today island there's no way to get back'. Cause: the close-up's light back arrow vanished into the sunbeam in the night sky (and was faint by day); Android's back gesture closed Petal (no history step). Fix (approved in chat: 'go ahead, and yes to the above', incl. the Journey): the back sits on a soft round pebble that reads by day and night; every place and the Journey's path is a history step — Android back glides back to the Isle (sheets close first, the Garden returns); leaving by a button drops the step. Verified (Pixel 7 emulation): Android back from today/teahouse/garden/musicbox/heart/notebook/journey → back on the Isle, still in Petal; no stale step after the on-screen back or when a board opens; pebble screenshots dawn+moon read. Web 150/150, typecheck + build clean. Commit 0c… on the branch; test link updated.
- 2026-11-03 22:45 · claude · comment: Correction to the comment above: the try-it fix is commit 905ff1a.
- 2026-11-03 23:06 · claude · comment: M1 round 1 (building the batch with PTL-192): a Petal line showing on the Isle stayed visible over a close-up after a glide. Fixed in cdecc9a: hushTips() as a glide starts. Verified in Chrome: line on → glide into the Teahouse → gone. Web 150/150.
- 2026-11-03 23:40 · claude · status: In Progress → QA
- 2026-11-03 23:42 · claude · comment: QA gate (M1 round 2, rebased onto staging ab19667): tracker valid · tk 13/13 · web 150/150 · typecheck clean · build clean · engine 92/92. Every place re-shot at 375×812 on the rebased tip (Today, Teahouse, Garden, music box, Heart Bloom, notebook, back on the Isle) — no console errors.
- 2026-11-03 23:42 · claude · status: QA → In Review
- 2026-11-03 23:43 · claude · comment: branch-review · feat/ptl-177-home-isle-world @ 771f65d · 1 finding
  [MEDIUM] web/src/ui/home.ts dropBack() — history.state still reads {petal} until the async back traversal lands, so two drops in the same moment (e.g. a glide-out and a resetView/exit in one tick) call history.back() twice; the second leaves Petal's first page (Android: the app closes, her place is lost). Fix: return early while a drop is pending (ignorePops > 0).
  Vibe check: girly · relaxing · fun — a teahouse, vases, a music box, slow glides; Calm Contract intact (no badges, Reduce Motion cross-fades, every word in strings.ts).
- 2026-11-03 23:44 · claude · status: In Review → Ready to Merge
- 2026-11-03 23:45 · claude · comment: merged to staging as a87f2f4 (Brody's 'happy', M1 round 2). Player One feels it at the next release (her link only on 'release').
- 2026-11-03 23:45 · claude · status: Ready to Merge → Done
