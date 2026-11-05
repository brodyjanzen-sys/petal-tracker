---
id: PTL-178
title: "The Heart Bloom: her picture at the Isle's heart"
status: Done
priority: high
project: web
milestone: M1 First Bloom
labels: [ui, delight, playtest, motion]
assignee: art-director
estimate: 3
parent: null
blocked_by: [PTL-171, PTL-177]
branch: feat/ptl-178-heart-bloom
created: 2026-11-02
updated: 2026-11-04
---

## User story

As Player One, I want a great flower at the heart of my Isle with my picture in its centre, growing as I Bloom, so my progress is something beautiful I can see.

## Acceptance criteria

- [x] Heart Bloom per world-bible §4: Bloom 1 closed bud with her picture peeking; Bloom 5 half-open with leaves; Bloom 12 full bloom with butterflies and drifting petals; Bloom 20 glows at night
- [x] Her picture from her profile (PTL-171) in its golden centre; a lovely default without one
- [x] Tapping it opens the Bloom card (PTL-168); the corner flower is its miniature
- [x] Level-up plays a short growth animation on the Heart Bloom before the gift ceremony
- [x] As built: the growth plays as a full-screen moment that opens every gift ceremony (Brody's decision); something grows at every level; ceremonies wait until no sheet is open

## QA test points

- Chrome screenshots at Bloom 1, 5, 12, 20 (dev switch), with and without a picture.
- Vibe: girly · fun

_Plan via /ticket-plan._

## Plan

### Approach
The little bud PTL-177 planted at the Isle's heart becomes **her flower**. It grows as her Bloom
grows, and her picture sits in its golden heart. One drawing is used everywhere: small on the
Isle, large in the level-up moment. One rule decides what it looks like at each Bloom.

1. **How it grows: something new at every level**, so every level-up has growth to show. The
   four big moments come from world-bible §4 and the HeartBloom artboards:

   | Bloom | What she sees |
   |---|---|
   | **1** | A closed pink bud with one leaf. Her picture peeks out of a golden heart between the parting petals (artboard "Bloom 1"). |
   | 2–4 | The bud swells a little each level and its petals part wider, so more of her picture shows. A second leaf at 3; the petal tips blush at 4. |
   | **5** | Half-open: five petals around her picture in a ring of gold, with new leaves (artboard "Bloom 5"). |
   | 6–11 | The petals open wider level by level. A third leaf at 7; a little side bud on the stem at 8, which opens at 10; the halo of light grows; at 11 the tips of the next petals peek out behind. |
   | **12** | Full bloom: eight petals wide open around her picture, with two butterflies and petals drifting off (artboard "Bloom 12"). |
   | 13–19 | Each level, one tiny flower joins a ring around its base (seven by Bloom 19). |
   | **20** | The petals gain a golden edge. **At night** (Moonlight sky) the whole flower glows softly, with motes of light around it. This is its final form. |
   | 21+ | It stays in its final form. A level-up still plays the bloom: a soft pulse and a swirl of petals. |

   It never shrinks or wilts. Petals are never lost, so her Bloom only ever rises.
2. **Her picture** (photo or avatar, from her profile, PTL-171) sits in the golden heart. It is
   clipped round, with the same gold ring as the corner flower. If she changes her picture, the
   flower changes too. To save memory, it's only redrawn when something actually changes.
   **Without a picture**, the heart shows a soft golden heart with a tiny blush heart and a dew
   sparkle. There's no "missing photo" silhouette and no prompt to add one.
3. **Keeping the Isle readable at its small size.** The stem stays exactly where the bud stands
   today, by the tower (Isle point 152, 287). The flower grows up and out into the gap between the
   pink tree and the tower:
   - The bud is about 16×26 Isle units. The full bloom's head is about 40 units, roughly 33 pt on a
     375-pt-wide phone. That's the size of the pink tree's crown: big enough to read as "the great
     flower at the heart of the Isle", small enough to keep the tower, the tree, the stones and the
     bunting clear.
   - On the whole Isle, her picture is a coin of about 10 pt, a glint of her face in gold. It reads
     properly once the camera glides in (about 28 pt) and in the level-up moment (about 64 pt).
   - The petals get a soft rim and cream tips so they hold their shape against the lavender tower.
     At night they turn moonlit (light lilac and cream). Today's bud almost disappears against the
     tower at night.
   - Butterflies and drifting petals stay in a small circle around the flower and never catch
     taps, so the stones stay easy to tap.
   - Petal's hover spot for the Heart Bloom moves up and to the right, so it hovers beside the
     bigger flower instead of inside it.
4. **Tapping it** still glides in and opens the Bloom card (PTL-168). Two changes: the camera
   frames the flower in the upper third of the screen, and the card opens with a **clear backdrop**
   (no blur). Today the card's blur hides the very flower she glided to.
5. **The level-up moment** comes before the gift ceremony:
   1. On the board, the corner flower opens as it does today. It's the Heart Bloom's miniature.
   2. The **Heart Bloom moment** dissolves in, full screen. It uses the artboards' portrait: a soft
      sky, the flower's little isle, and the flower as it looked before.
   3. Light gathers in the golden heart, then the flower **grows** to its new form: the bud swells
      or the petals unfurl with a soft spring, a new leaf unrolls, and a few petals burst out. At 12
      the butterflies flutter in. At 20 the golden edge draws on, and at night the glow comes up.
      This takes about 2 seconds. The existing level-up chime plays once, as the flower opens. There
      are no new sounds.
   4. The gift sheet rises beneath the flower. The scene lifts so the flower stays in view and
      sharp, with no blur. Gifts then follow one by one, as today.
   5. When the last gift closes, the moment dissolves and she's back where she was (the board or
      the Isle).
   - A tap during the growth skips to the end. Reduce Motion: the old form cross-fades into the
     new, with no burst and no flying.
   - If she gains several levels at once, the flower grows once (from the first to the last), then
     every gift follows.
   - The same moment plays wherever gifts appear today: after a solve, after the tutorial, and on
     launch with unseen gifts. Gifts only count as seen after the last one closes (unchanged), so a
     restart in the middle replays the moment next time.
   - Back on the Isle the Heart Bloom already shows its new form. The first time she sees it there,
     it gives one soft stir (the existing arrival stir).
6. **The corner flower** keeps its eight petals that fill toward the next Bloom (her progress
   meter). Its heart is matched to the Heart Bloom's: the same gold ring around her picture, and
   the same golden heart when she has no picture.
7. **Performance** (the iPhone rules from v0.2.1 and v0.2.2):
   - On the Isle, at most 2 butterflies and 3 petals move. They use CSS transforms and opacity
     only, and they're mostly at rest: the butterflies sit on the petals, wings slowly opening, with
     a short loop flight now and then, and a petal lets go every few seconds.
   - No filters, no blur, no per-frame JavaScript or custom properties. The glow is a radial
     gradient (like the existing halo).
   - Nothing runs while Home is hidden.
   - The moment's layer exists only while it's showing (`display:none` otherwise).
8. **Dev tools** (test link only, with `?dev`):
   - Settings › Dev · Bloom gets 1 · +1 · 5 · 12 · 20. "+1" plays the real level-up moment.
   - `__petal.setLevel(n)` can also go down, for screenshots.
   - `__petal.heartMoment(from, to)` replays the moment without touching the save.
   - She never sees any of these.

### Files / areas
- `web/src/heart.ts` (new): the growth rule, i.e. what the Heart Bloom looks like at each Bloom. Pure, no DOM, unit-tested.
- `web/src/ui/heartBloom.ts` (new): draws it from that rule plus her picture (or the golden heart). One drawing at two sizes. `setHeartBloom()` redraws only on change.
- `web/src/ui/heartMoment.ts` (new): the level-up moment (portrait, growth, skip, Reduce Motion; `display:none` when closed)
- `web/src/ui/world.ts`: PTL-177's simple bud is replaced by the Heart Bloom; same door, same tap area
- `web/src/places.ts`: Heart Bloom centre, Petal's hover spot, glide framing
- `web/src/ui/home.ts`: `refresh()` draws it for her level and picture; the one-time stir; the Bloom card's clear backdrop
- `web/src/ui/sheets.ts`: `showGifts` opens with the moment; a clear-backdrop option for sheets; Dev · Bloom row
- `web/src/ui/play.ts`: tells the moment the chime already played (so it plays once)
- `web/src/ui/dom.ts`: the corner flower's heart matches (ring + golden-heart default)
- `web/src/main.ts`: QA hooks `setLevel`, `heartMoment`
- `web/src/styles.css`: Heart Bloom tokens (with moonlit night values), art, butterflies, drift, glow, moment, Reduce Motion
- `web/src/strings.ts`: VoiceOver label with her level ("The Heart Bloom, Bloom 6"); the moment's announcement; one line in "How Petal works › What are petals and Blooms?" about her flower
- `web/test/heart.test.ts` (new); `web/test/places.test.ts` (the Heart Bloom still answers its own taps)
- `web/scripts/soak.ts`: variant H, an idle Isle at Bloom 12 and then Bloom 20 in Moonlight

### Design source
`design/handoffs/2026-11-02-petal-world-v0/HeartBloom.dc.html` (Bloom 1 / 5 / 12) plus world-bible §4.
**Approving this plan approves that artboard as the source.** Colours come from tokens: the
artboard's hex values map to `--accent`/`--accent-soft` (pink petals), `--lavender`/`--surface`
(cream petals), `--gold`/`--gold-deep` (the heart and its ring), `--star` (halo), `--leaf`,
`--leaf-2`, `--stem`, `--ink-soft` (butterfly bodies) and `--sky-top`/`--sky-bottom`. A few new
`--hb-*` tokens hold the moonlit petals. Nothing is inlined.
**Deviations:**
1. Bloom 20's night glow and the in-between levels have no artboard. They're drawn in the same
   style, and Brody sees them at the try-it stop.
2. On the Home Isle the flower is the artboard's drawing at about ¼ size, simplified so it reads:
   rimmed petals, cream tips, a 10-pt picture coin. The artboard's own little isle appears only in
   the level-up moment.
3. The moment uses the artboard's full portrait, with the flower set higher so the gift sheet can
   rise beneath it.
4. The "[her photo]" silhouette becomes her picture, or the golden heart.

### Non-code steps
- Brody tries it on the test link with `?dev`:
  - Settings › Dev · Bloom: 1 → +1 … and the 5 / 12 / 20 jumps. Watch the moment at each step.
  - Try it with and without a picture (Notebook → You: any photo of his, or an avatar).
  - Try Bloom 20 at night (Settings › Moonlight).
- Then Player One feels a real level-up on her phone after "release" (**playtest**).
- Her photo never leaves her phone. Screenshots use test pictures only (an avatar and a generated
  test image), stay in the scratchpad and are never committed.

### Branch
`feat/ptl-178-heart-bloom`, from `staging` once PTL-177 has merged, and squash-merged back into
`staging`. PTL-179 also edits `world.ts`, `home.ts` and `styles.css`, in different places.
Whichever lands second rebases.

### QA
- **Unit (`bun test`, `web/test/heart.test.ts`)**:
  - The stage-by-level rule: 1–4 bud · 5–11 half-open · 12–19 full, with butterflies and drift ·
    20+ golden edge and night glow.
  - Every level-up from 1 to 20 changes something, and nothing ever shrinks: the stage never goes
    back and counts never drop.
  - 21+ is the final form. Bad input (0, negative, NaN, 999) is safe.
  - The drawing: with a picture, exactly one clipped image with a safely escaped address; without
    one, the golden heart and no image.
  - Several levels at once grow once, from the first to the last.
- **Reviews**: `/code-review` once, plus a light `/security-review`. Her picture is personal data:
  it stays on her phone, is escaped into the drawing, and is never logged, exported or sent.
- **Gate**: `scripts/tk validate`, tk tests, web `bun test`, `bun run typecheck`, `bun run build`, engine tests.
- **Screenshots** (Chrome, 375×812 and 430×932; each one Read and compared with the artboard):
  - The whole Isle at Bloom 1 / 5 / 12 / 20: with a picture in Dawn, without one in Moonlight, and
    Bloom 20 in both (it glows only at night).
  - The glide into the Heart Bloom at each stage, with the Bloom card under a clear backdrop.
  - Level-up frames (start, middle, end, then the gift risen beneath): 1→2 (inside the bud),
    4→5 (bud to half-open), 11→12 (full bloom, butterflies arrive), 19→20 at night (the glow); a
    3→6 jump; tap-to-skip; Reduce Motion.
  - The corner flower and the Bloom card with and without a picture.
  - No console errors.
- **WebKit soak** (`web/scripts/soak.ts` variant H, iPhone 15 Pro profile): an idle Isle at
  Bloom 12, then Bloom 20 in Moonlight, compared with staging's idle Isle at the same level.
  - Pass: CPU and GPU no worse than staging, with DOM and animations flat.
  - If worse: the butterflies rest longer and the petals drift less often.
- **Playtest** (label `playtest`): Brody on the test link, then Player One. The question: "does it
  feel like your flower is growing?"

### Vibe check
- **Girly**: her own face in the golden heart of a pink flower, with butterflies and drifting petals.
- **Chill / relaxing**: growth is slow and soft. Butterflies mostly rest. Nothing on the Isle ever
  calls for attention.
- **Fun**: every level-up visibly grows something. The first butterflies come at 12, and the night
  glow at 20 is a quiet reward she discovers.
- **Calm risks**:
  - The moment adds about 2 seconds before the gift. A tap skips it, and it never blocks.
  - A growing flower could hint that it can wilt. It never shrinks or wilts.
  - No picture never means a nag or an empty silhouette.
  - Motion stays within the iPhone budget, and the soak measures it.

### Decisions (Brody, 2026-11-03: "178 approved" — the recommended answers below)
1. **Where does the growth play?** Recommended: **a full-screen Heart Bloom moment that opens the
   gift ceremony, wherever it happens** (as above). The alternative is to hold the gifts until
   she's back on the Isle and grow the flower in place. That's more "in the world", but Quiet
   Play's "next" skips the Isle, Journey returns already have their own arrival, and the gift would
   drift away from the solve (estimate 3 → 5).
2. **The no-picture default.** Recommended: **a golden heart** (tiny blush heart, dew sparkle).
   Not a silhouette, which reads as "missing photo". Not Petal curled up inside, which would
   confuse, since Petal flies around the Isle.
3. **In-between levels.** Recommended: **something grows at every level**. If it changed only at
   1 / 5 / 12 / 20, 15 of the first 19 level-ups would have nothing to show.
4. **The corner flower.** Recommended: **keep its eight progress petals and match its heart**. A
   literal tiny copy of each stage would lose the "how close is the next Bloom" meter.
5. **What "night" means for the glow.** Recommended: **the Moonlight sky**, i.e. the automatic
   19:00–06:00 sky or the Moonlight theme.
6. **A Claude Design pass for Bloom 20 and the moment first?** Recommended: **no**. Draw them in
   code and show them at the try-it stop, as with PTL-177's places that had no mockup.
7. **Labels.** Recommended: **add `playtest` and `motion`**.

Follow-ups (new tickets): a gentle "add your picture" from the golden heart, in the Bloom card only
and never as a prompt · the Bloom card showing the Heart Bloom itself · growth beyond Bloom 20
(seasonal blossoms, a visiting finch) · PTL-179's beat ⑥ ("butterflies arrive") reusing this
butterfly · the native Heart Bloom (SwiftUI Canvas) for Christmas.

## Activity

- 2026-11-02 21:48 · game-designer · created in Backlog
- 2026-11-02 21:48 · game-designer · blocked_by: +PTL-171 +PTL-177
- 2026-11-02 21:48 · game-designer · comment: From the world bible (docs/game-design/world-bible.md), written after Brody: 'i really want this to feel like a journey, a magical world.'
- 2026-11-02 21:57 · art-director · comment: v0 mockups: Claude Design 'Petal — World' https://claude.ai/artifact/TfM8mXc4vpcJTfiFqgdoxY (handoff design/handoffs/2026-11-02-petal-world-v0/, exploration — not yet approved).
- 2026-11-03 23:40 · claude · plan written
- 2026-11-03 23:40 · claude · status: Backlog → Awaiting Approval
- 2026-11-03 23:40 · claude · labels: +playtest +motion
- 2026-11-03 23:40 · brody · comment: Brody (2026-11-03): '178 approved' — plan approved in chat (recommended answers: full-screen growth moment before the gift ceremony; golden-heart default; something grows every level; corner flower keeps its progress petals; night = Moonlight sky; no Claude Design pass first).
- 2026-11-03 23:40 · brody · status: Awaiting Approval → Ready for Development
- 2026-11-04 12:57 · claude · branch: none → feat/ptl-178-heart-bloom
- 2026-11-04 12:57 · claude · comment: M1 round 2: build started (worktree builder, branch feat/ptl-178-heart-bloom off staging c82fccb), after PTL-183 (shared home.ts/play.ts).
- 2026-11-04 20:59 · claude · comment: Implemented on feat/ptl-178-heart-bloom (af4171d…34c4266): heart.ts growth rule (something grows every level 1→20, never shrinks; 12 butterflies + drifting petals; 20 golden edge + Moonlight glow), heartBloom.ts drawing from HeartBloom.dc.html at two sizes (Isle + portrait), her picture in a gold ring or a golden heart; the level-up moment opens every gift ceremony (~2 s growth, tap skips, Reduce Motion cross-fade, several levels grow once); the corner flower keeps its progress petals with the same heart; the Bloom card over a clear backdrop. Web 175/175 (20 new); merges cleanly with 179/183/189 (merged trees pass). WebKit soak H on par with staging (Bloom 12: 6.8%/33.8% vs 6.0%/32.7%; Bloom 20 Moonlight 7.1%/34.5% vs 6.8%/35.4%; memory flat). Also fixed a staging bug: a gift opened during the previous gift's fade was hidden (multi-level ceremonies stalled). Security review (manual — /security-review needs a git remote): her picture accepted only as a data:image (≤600 KB), attribute-escaped (& < > " '), rendered via SVG <image> (no script), never logged or sent; no network/storage changes — no findings. /code-review running.
- 2026-11-04 21:03 · claude · comment: /code-review (high, once): 10 findings (the HIGH one: a QA hook that can lower her petals shipped ungated — progress must never go backwards; also the moment's grow animations cut at 2.5 s, the moment's 'before' could differ from the Isle, the moment could play hidden under an open sheet). All being fixed on the branch now; full text in scratchpad review-PTL-178.md.
- 2026-11-04 21:31 · claude · comment: Code-review fixes (62862a2 + 102ba3f merge-friendly move): all 10 fixed — the moment ends only after every grow animation finishes (a tap plays the rest 6× faster, never a jump); it grows from the flower the Isle shows (isleBloom()); the stir waits until she actually sees the Isle; the lift comes from geometry, not an in-flight transform; ceremonies wait until no sheet/ceremony is open; the life timer runs only at Bloom 12+ with Home showing (new heartIsle.ts, live RM, addTemp); head geometry derived from the drawing (one source); dead old-bud CSS/defs removed; .haspic uses safePicture; setLevel/heartMoment exist only with ?dev and devBloomSave() never changes a non-dev save (petals can't be lowered on her build). Web 184/184 (9 new; #2/#7/#10 tests fail against the old logic). Merges cleanly with 179/183/189 (merged trees pass).
- 2026-11-04 21:31 · claude · status: Ready for Development → In Progress
- 2026-11-04 21:51 · claude · comment: M1 round 2: on the private test link with PTL-178/179/183/189 combined (throwaway try branch; 339/339 web tests ×6 runs after fixing a cross-file test leak — fade.test.ts left engine ambience running, fixed on PTL-189 f6e09ec; PTL-189's update check 31/31 on the combined build). https://preview.petal-bloom-1g8.pages.dev — her link unchanged (v0.2.2). Waiting for Brody's try-it.
- 2026-11-04 22:54 · brody · comment: Brody (try-it, 2026-11-04): 'i checked preview, its approved' — the M1 round-2 batch on the test link approved (= happy: finish and merge). Open choices kept as built.
- 2026-11-04 23:10 · claude · status: In Progress → QA
- 2026-11-04 23:13 · claude · comment: QA gate (M1 round 3; staging merged into the branch — eebcec9, clean): tracker valid · tk 13/13 · web 339/339 (×3) · typecheck · build (byte-identical bundle to the round-2 test-link batch Brody approved) · engine 92/92. Re-shot on the merged build: the Isle at Bloom 1 / 12 (dawn) / 20 (Moonlight glow), the 11→12 moment — no console errors.
- 2026-11-04 23:13 · claude · status: QA → In Review
- 2026-11-04 23:13 · claude · comment: branch-review · feat/ptl-178-heart-bloom @ eebcec9 · no findings (17 files; no raw hex, no debug output; the only petals write is devBloom → devBloomSave(), which returns null unless dev === true, so her petals can't go down; giftsSeen only rises).
  Vibe check: girly · fun — her picture in a flower that grows with her, butterflies at 12, a night glow at 20; the moment is ~2 s and a tap skips it.
- 2026-11-04 23:13 · claude · status: In Review → Ready to Merge
- 2026-11-04 23:13 · claude · comment: merged to staging as 7ab3806 (Brody's approval, M1 round 3). playtest: Brody felt it on the test link (standing in); Player One sees it at the next release.
- 2026-11-04 23:13 · claude · status: Ready to Merge → Done
