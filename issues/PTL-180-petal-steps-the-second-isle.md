---
id: PTL-180
title: "Petal Steps: the second isle"
status: Done
priority: high
project: web
milestone: M1 First Bloom
labels: [design, feature, delight, playtest]
assignee: art-director
estimate: 5
parent: null
blocked_by: [PTL-179, PTL-183, PTL-197]
branch: feat/ptl-180-petal-steps
created: 2026-11-02
updated: 2026-11-07
---

## User story

As Player One, I want to cross the bridge from Dawn Garden into Petal Steps and wake it up — blossoms, lanterns, doves and a great sakura that sings — the Chime Tree.

## Acceptance criteria

- [x] Petal Steps per world-bible §3.2 in the Blossom Isles look (the approved Petal Steps boards): three flower tiers on one stem, two flights of rounded stone steps, the petal waterfall into a pool, the dew stream, stone lanterns, two flower arches (one with a wind chime), blossom trees, doves, and the Chime Tree with nine chimes on the top tier; Lavender Rain + ambience, 9 restore beats (PTL-179's beats file), inhabitants, keepsake
- [x] The crossing from Dawn Garden through the Gate on every visit (under ~1.5 s; Reduce Motion cross-fade); Dawn Garden's drawing unchanged from PTL-197's
- [x] Postcard on finale (with PTL-183's scrapbook); after the finale she stays on the restored Petal Steps with the Road running on into the mist
- [x] Petal Steps seen in the distance from the Home Isle, waking with her (not tappable until PTL-182)
- [x] Split (Brody, 2026-11-04): the arrival vignette and the Chime Tree's finale are PTL-195; both reach her in one release

## QA test points

- Screenshots read against the Petal Steps boards: beats 0/5/9 (dawn) and 9 (Moonlight), the crossing there and back, the distant isle from home, the finale postcard; WebKit beats 0/9; no console errors.
- Vibe: girly · fun

## Plan

### Approach
Today every chapter after Dawn Garden borrows the Home Isle's path. With this ticket, Chapter 2 becomes a real place: **Petal Steps**.
- What it is: three flower isles climbing one stem as tiers, joined by flights of rounded stone steps. Stone lanterns, a dew stream, a petal waterfall, wind chimes, and a great sakura hung with chimes — the Chime Tree.
- It's drawn in the **Blossom Isles** look (PTL-197).
- She crosses from Dawn Garden through the Gate and the mist parts. She finds the place pale and quiet.
- She wakes it one stone at a time, to Lavender Rain, soft rain on leaves and wind chimes, until the Chime Tree sings at the finale.

**Split (Brody, 2026-11-04).**
- This ticket is **Petal Steps, the place** (parts 1–6 below, estimate 5).
- **PTL-195 · Arriving at Petal Steps & the Chime Tree** (parts 7–8 of the original plan, estimate 3) is blocked by this one.
- The arrival and the Chime Tree's song happen only once each. So she must never reach Petal Steps on a build that has the place but not its ceremony: the two reach her **together, in one release**.

**Builds on PTL-197 (the Blossom reskin).** This ticket branches after PTL-197 merges and draws with its toolkit (`ui/blossom.ts`) and its bloom colours and pale twins. "Dawn Garden unchanged" now means unchanged from PTL-197's drawing.

**1. Places become real: one Road, a world for each place.**
- **Dawn Garden stays exactly as PTL-197 drew it.** The Home Isle is still home and the hub, and its Journey path doesn't change. A test checks that its drawing comes out identical to PTL-197's.
- **Each place on the Road gets its own drawing**, called its *world*: its isle, its nine stones, where its mist clears, where Petal hovers, and how the Road view frames it.
  - The parts every place shares move out of `world.ts` and `isleArt.ts` into a shared builder that reads each place's data (`ROADS` in `places.ts`).
  - Those parts are the stones, the lit trail, the mist puffs and their nine clearings, and PTL-179's colour washes.
  - Dawn Garden's data is PTL-197's numbers, moved but not changed.
- **Her Journey decides which world the Road shows:**
  - Chapter 1 shows Dawn Garden's own path.
  - Chapter 2 shows Petal Steps.
  - Chapter 3 onward keeps today's fallback (Dawn Garden's path, its seed-stones gold) until Mist Lake (PTL-181) and the other places are drawn.
- **Only one world is ever drawn on screen.** Petal Steps is built the first time it's needed. It's `display:none` whenever she isn't there, and Dawn Garden is hidden while she is (PTL-188 rule).
- **Petal stays one creature**, carried across under the mist, so its naps, glances and flights keep working.

**2. The crossing: Dawn Garden to Petal Steps, on every visit.** This happens when she taps the Gate, the road button or Petal while she's in Chapter 2:
1. The camera glides toward the Gate and Petal flies ahead through the flower arch (about 0.6 s).
2. A soft mist sweeps across, using the existing hush and wisps (no blur). Under it, Dawn Garden goes and Petal Steps comes, and the fountain fades into soft rain on leaves.
3. Petal Steps rises into view from just below, as if the Road has reached its foot. The camera settles on Petal Steps' Road, the whole place in view as the boards frame it, and the stones wake one by one, singing as they do today.

The whole crossing takes about 1.5 s, close to today's 1.05 s zoom onto the path.
- Going back reverses it in about 1.2 s and lands on the whole Home Isle.
- With Reduce Motion it's a 0.6 s cross-fade.
- When she comes back from a board she's simply on Petal Steps, with no crossing.
- The very first visit plays the full arrival instead (PTL-195).

**3. How Petal Steps looks** (world-bible §3.2, drawn in Blossom from the Petal Steps boards).

*Composition:* the same 393×560 frame as the Home Isle, so the camera code is shared. The Road view frames the whole place a little larger than the Home Isle (the boards use about 1.08×, not the Home path's 1.35–1.9× zoom).
- **Three flower isles as tiers on one stem.**
  - They're sakura flowers like the Home Isle: notched petals with rolled rims, little meadows, sepals beneath.
  - The stem curls up out of the clouds and branches to hold all three.
  - A wide low tier at the lower left (centre 118,432), a smaller middle tier up to the right (262,330), and the top tier above (196,210). They zigzag up.
- **Two ordinary flights of rounded stone steps**: soft cream treads with lit tops and no outlines.
  - Low tier → middle tier, rising to the right; middle → top, rising to the left.
  - Plain stairs: no illusions.
- **A petal waterfall:** a soft pink ribbon of falling petals from the top tier's left petal into a pool on the low tier.
- **A dew stream** from a spring on the middle tier, running down beside the lower flight into the pool.
- **Three stone lanterns** with petal caps: by the lower flight, on the middle tier, on the top tier.
- **Two flower arches:** a low one greeting the Road at the lower left, which holds a little wind chime, and a higher one at the top of the steps.
- **Round blossom trees:** a big one at the front left of the low tier, and one on the middle tier.
- **Two white doves** on the middle tier (from beat 6), and **two sparrows** in the moss (from beat 7 — not on the boards, so they're drawn tiny in the doves' style).
- **On the top tier, the Chime Tree** — the place's centrepiece (Brody, 2026-11-04: no impossible-geometry illusions; the Endless Stair is gone).
  - A great sakura: a soft trunk, and nine boughs leaving it at different heights and spreading like an umbrella.
  - A soft cloud of blossom on each bough, or closed buds while it sleeps.
  - **Nine pearl chimes, one per bough and one per digit.** Digit 1's, the longest and lowest, hangs at the far left; digit 9's, the shortest and highest, at the far right.
  - It's drawn from data (`BOUGHS`), so PTL-195 can open its boughs one by one.

**The Road and the stones.**
- The Road arrives at the lower left from Dawn Garden.
- Its nine stones climb the tiers — three on the low tier, three on the middle, three on the top — and the ninth waits at the Chime Tree's foot.
- Positions: (50,440) (98,457) (166,428) (228,344) (282,352) (300,318) (160,226) (204,236) (240,216). Stones 5–6 are nudged a few units apart so their tap areas don't overlap.
- Plenty of sky stays open around it, like a print. The Chime Tree's umbrella is the focal point at the top, and the petal-fall leads the eye back down to the path.

*Light:* **late morning, from the upper right** (the boards put the sun there). Dawn Garden's sun is low and comes from the left. Here the faces turned to the right are the bright ones, so the hour moves on as the journey does.

*Colours:* all from PTL-197's bloom family. There are no new tokens.

| Role | Tokens (Dawn and Moonlight values from the bloom family) |
|---|---|
| Flower tiers: tops, rims, undersides | `bloom-petal-light` / `bloom-petal` / `bloom-petal-deep` / `bloom-petal-under`; rim light `bloom-rim` |
| Meadows (moss), stem, sepals | `bloom-meadow-light` / `-meadow` / `-meadow-deep`; `bloom-sepal` / `-sepal-deep` |
| Stone steps and lanterns | `bloom-cream` / `bloom-cream-shade`; lantern caps `bloom-petal`, their light `bloom-window` |
| Pool and dew stream | `bloom-water`, `bloom-dew` |
| Petal-fall | `bloom-petal-light`, `bloom-petal`, `bloom-petal-deep` |
| Blossom trees and flower arches | trunks `bloom-bark`; blossom in the petal family; little flowers `bloom-dew`; arch leaves `bloom-sepal` |
| The Chime Tree | bark `bloom-bark` / `bloom-bark-shade`; canopy in the petal family; chimes `bloom-chime` / `bloom-chime-shade` |
| Doves and sparrows | `bloom-dew`, `bloom-chime`; beaks `bloom-pollen-deep` |
| Seed-stones | `bloom-pollen` / `bloom-pollen-deep` |
| Sky, clouds, sun | PTL-197's Blossom sky: `bloom-sky-*`, `bloom-cloud` / `-cloud-shade`, `bloom-sun` |

- **The mix:** pink flower tiers with green meadows, cream stone and white blossom on the trees. Plum ink appears only in tiny details like eyes and cords.
- **Moonlight** comes from the bloom tokens' night values (the Moonlight board).
- **Pale twins:** every scenery colour is a bloom token with PTL-197's pale twin (`--bloom-*-pale`).
- **No `--ps-*` family.** The boards don't need one: `bloom-bark` and `bloom-chime` were made for Petal Steps. There's no hex in the art file.

**4. The nine beats, as data for PTL-179's beats file.**
- They go in `audio/places/petal-steps.json`: Chapter 2, signature track Lavender Rain, ambience "rain".
- Petal Steps uses the same nine voices as Dawn Garden in its own order.
- Two new *flavours* make them sound like this place: wind chimes and doves.

The magic and colours follow the Beat0, Beat5 and Main boards:

| Beat | Magic that returns (new art) | Colour comes back to | Voice that joins |
|---|---|---|---|
| 0 | — | nothing yet: the whole place is pale, the Chime Tree bare and in bud | the hushed bed: a very soft pad and soft rain on leaves, far off |
| 1 | petals begin to drift: the petal-fall starts and a few sakura petals join the sky | the petal-fall | the pad warms |
| 2 | the first blossom tree wakes (its blossoms open) | the big tree at the front left of the low tier | the arpeggio, one note a beat on the track's pluck (Rhodes in Lavender Rain) |
| 3 | the stone lanterns warm | the three stone lanterns | soft bass |
| 4 | a stream finds its way down the steps | the dew stream, the pool, the low tier and the lower flight of steps | water: the rain comes close, droplets on scale notes |
| 5 | the wind chime sings, swaying under the low arch | both flower arches and the little chime | bells, *wind* flavour: two or three chord tones tumbling together now and then, like a breeze through glass |
| 6 | two white doves return to the middle tier | the middle tier and its blossom tree | birds, *dove* flavour: a soft, low two-note coo on scale tones |
| 7 | moss greens the tiers, and two sparrows hop in it | every meadow, the stem and the sepals | piano answers (Rhodes in Lavender Rain) |
| 8 | the petal-rain falls **upward** for a breath: the sky's petals and the petal-fall rise for about 3 s, then settle | the top tier and the upper flight of steps | the melody: the track's motif comes back |
| 9 | the Chime Tree | the Chime Tree in full bloom on the top tier, then the last mist lifts → **full colour** | the full track |

- **The inhabitants** are the doves (⑥) and the sparrows (⑦). They're small and simple and never ask for anything.
- **The place's own sound.** Its bed is rain on leaves: the engine's existing rain sound, hushed at beat 0 and close from ④. The wind chimes join at ⑤. As PTL-179 set out, the bed belongs to the *place*:
  - She hears rain at Petal Steps and on its Journey boards.
  - The Home Isle, Today and the Teahouse keep Dawn Garden's fountain and finches.
  - The voices play in whatever track she's chosen, always in key.
- **Cheap by design** (the iPhone rules from v0.2.1/v0.2.2):
  - The drifting and upward petals use the sky canvas, which already runs every frame, so they add nothing to the page.
  - The petal-fall and the stream use the dashed flowing line that Dawn Garden's stream already uses.
  - The lanterns pulse like the existing glows. The arch's little chime sways, and the doves are small moving loops.
  - Shapes are merged by PTL-197's rule. Each bough's blossom is three paths, not the boards' ~70 shapes. Each flight of steps is a few paths. Flowers are merged by colour.
  - No blur, no filters, no colour values changed every frame.
  - A test keeps Petal Steps' drawing within the Home Isle's counts of shapes and animations (PTL-197's).

**5. What she sees on the Home Isle afterwards.**
- **Petal Steps in the distance** (the DistantIsle board). Once she has reached it, Petal Steps floats small in the sky above the Gate, at the top of the Road onward's seed-stones (about 252,64, at quarter size).
  - It's a simplified miniature of about two dozen shapes: three tiny flower tiers on their stem, the petal-fall and the Chime Tree's umbrella. It is not the whole drawing shrunk.
  - It starts misty and pale and takes its colour as she wakes it, with its own awake classes switched once per beat.
  - After its finale it's in full colour, with tiny lanterns lit at night.
  - It can't be tapped yet. The Sky Chart (PTL-182) adds "glide over and admire it".
  - Nothing appears before she gets there, so nothing is spoiled.
- **The titles.**
  - The Home Isle's title says **Dawn Garden**, the place she's looking at. The DistantIsle board shows "Petal Steps" there; Brody's decision wins.
  - The Road's title says where she's travelling.
  - Today the Home Isle shows the current chapter's name.
- **The scrapbook.** The Teahouse scrapbook gains Petal Steps' postcard and the pressed blossom bookmark (part 6, PTL-183).

**6. The finale and the postcard** (with PTL-183). At stone 9:
1. The stone blooms and the path sings (as now).
2. The Chime Tree washes into colour (its song is PTL-195's), the last mist lifts, and the full track comes in on the downbeat (PTL-179).
3. Petal cheers and says "Oh — it's singing!".
4. **Petal Steps' postcard** slides in, using PTL-183's moment (the Postcard board).
   - Its picture is the restored Petal Steps from the same drawing, in flat colours as PTL-197 does postcards.
   - It's cropped to the Chime Tree in bloom on its top tier, with a stone lantern and the upper arch, under a late-morning sky with the sun at the upper right.
   - It goes in PTL-183's list of postcard pictures.
5. Mist Lake's name appears.

**New:** after the finale she stays on Petal Steps, now restored.
- Petal waits at the foot of the Chime Tree.
- The Road's golden seed-stones run on from the top tier to the right, into the mist (the Main board), so the Road visibly continues from here.
- Her next stone opens Mist Lake's first puzzle.

Until PTL-195 lands, this finale has no song. That's why the two release together.

**Out of scope:**
- **Petal Steps' night secret** stays for Christmas (world-bible §7; referred to only by its key, S6 in `secrets.md`).
- **The once-per-place lore line** found in the world.
- **Doves visiting the Home Isle.** That's PTL-179's "friends return" follow-up.
- **Dawn Garden's arch-into-a-bridge moment:** dropped (Brody: no illusions; PTL-196 canceled).
- **Mist Lake** (PTL-181) and **the Sky Chart** (PTL-182). This ticket builds the per-place Road both of them reuse, and doesn't do their work.

### Files / areas
- `audio/places/petal-steps.json` (new): Chapter 2, Lavender Rain, ambience "rain", the nine beats (name, voice, flavour). It's shared data, so the native app can read it at Christmas.
- `web/src/restore.ts` (from PTL-179): load Petal Steps; `placeForChapter(chapter)`; voice flavours.
- `web/src/audio/soundscape.ts` (from PTL-179): the `wind` and `dove` flavours; the place's bed.
- `web/src/audio/engine.ts`:
  - wind-chime clusters and dove coos on the light voices (inside the 48-voice limit);
  - the bed follows the place: a slow cross-fade, with the old bed stopped and disconnected, the same way a track change swaps it today.
- `web/src/places.ts`: `ROADS` for each place — stones, the Road view's focus and zoom, mist puffs and clearings, and Petal's perches. Dawn Garden's values are PTL-197's numbers.
- `web/src/ui/world.ts` and `web/src/ui/isleArt.ts`:
  - the shared world builder (stones, trail, mist and clearings, Petal layer, `applyWorld`) fed by a place's data;
  - Dawn Garden's output doesn't change;
  - also the spot for the distant isle on the Home Isle.
- `web/src/ui/blossom.ts` (from PTL-197): the shared Blossom toolkit. It may gain the flower arch, stone lantern and step-flight helpers.
- `web/src/ui/petalSteps.ts` (new): the drawing, ported from `bsteps.py` with the toolkit.
  - Tiers, stem, steps, arches, lanterns, trees, pool, stream, petal-fall, moss, the little chime, doves and sparrows.
  - The Chime Tree: nine boughs with their nine chimes, from data (`BOUGHS`).
  - Every scenery shape is tagged with its beat (`data-rg`), each beat's gradients inside its tag.
  - `petalStepsMini()` draws the distant isle and `petalStepsPicture()` the postcard picture.
- `web/src/ui/home.ts`:
  - `road()`, which picks the world the Road shows;
  - the crossing there and back, with Petal carried across;
  - `enterJourney` / `playStone` / `arrive` working on that world;
  - the finale staying on Petal Steps;
  - the Home Isle's title and the distant isle's beats.
- `web/src/ui/canvas.ts`: `SKY.place()` adds sakura petals at Petal Steps from beat 1; `SKY.lift(s)` does the upward breath at beat 8. No new work each frame.
- `web/src/ui/postcard.ts` (from PTL-183): register Petal Steps' picture.
- `web/src/styles.css`: no new colour tokens (the bloom family is PTL-197's). Adds Petal Steps' shapes and loops, the distant isle's awake classes, the crossing and Reduce Motion.
- `web/src/strings.ts`: the "Petal Steps" VoiceOver label for its world; dev row labels.
- `web/src/main.ts`: QA hooks. PTL-179's `__petal.worldBeat(n)` now acts on the place on the Road; new `__petal.cross()`.
- `web/src/ui/sheets.ts`: a **Dev · Place** row (Dawn Garden / Petal Steps), shown only with `?dev`. It never touches the save.
- `web/scripts/soak.ts`: variant I — 20 crossings, then idling on Petal Steps at beat 9.
- `web/test/petalSteps.test.ts` (new); `web/test/places.test.ts`, `web/test/restore.test.ts` and `web/test/audio-lifetime.test.ts` (extended).
- `docs/game-design/world-bible.md` (a "§3.2 as built" note, with its Look line in Blossom), `docs/game-design/audio.md` (the two flavours), `docs/devlog.md`.
- `design/handoffs/<date>-petal-steps/` (the boards; see Design source).

### Design source
**The source (approved by Brody, 2026-11-05):**
- The Claude Design canvas "Petal — Petal Steps", https://claude.ai/artifact/MTx61uQDVSwW6GPpDdwYbP (version 9), redrawn in Blossom.
- **Its boards:**
  - **`Main`:** beat 9, dawn; the Road runs on.
  - **`Beat0`, `Beat5`:** the place pale, and with five regions awake.
  - **`Moonlight`:** beat 9 at night.
  - **`Chime1`–`Chime4`:** PTL-195's finale.
  - **`DistantIsle`:** Home, with Petal Steps far off.
  - **`Postcard`.**
  - **`Arrival`:** PTL-195.
- They're committed on this ticket's branch to `design/handoffs/<date>-petal-steps/` with a README and `canvas.json`.
- The generator that drew them (`bsteps.py`, `bps.py`, on PTL-197's shared core) is in PTL-197's handoff (`generator/`).
- World-bible §3.2 gives the content.

**Known deviations:**
1. **The distant isle** is a simplified miniature of about two dozen shapes. The board shrinks the whole drawing.
2. **The Home Isle's title** stays "Dawn Garden" (Brody's decision). The DistantIsle board shows "Petal Steps".
3. **The Chime Tree's rods** graduate from the longest (digit 1, left) to the shortest (digit 9, right). The boards draw them all one length.
4. **The sparrows** (beat 7) aren't on the boards. They're drawn tiny, in the doves' style.
5. **Stones 5–6** are nudged a few units apart; the boards have them 38 units apart.
6. **Shapes are merged** (PTL-197's rule) to stay within the Home Isle's counts.

The earlier deviations — one tree in colour at the arrival, the pale sky, blurred clouds, the cloud wall — are gone. The Blossom boards already draw the place all pale, in the Blossom sky, with plain-shape clouds and no wall.

**Keep these mockups away from Player One.** The place is meant to be a surprise on her journey.

### Non-code steps
- **Brody: where is she on the Road?** Peek at the dots under the road button on her phone, without asking her. If she's within a few days of finishing Dawn Garden, we bring this pair (and PTL-181) forward.
- **Try-it, for each ticket,** on the test link with `?dev`:
  - In Settings, set **Dev · Place** to Petal Steps and step **Dev · Isle** from 0 to 9. Listen for about 20 s at each step, on the phone speaker and on headphones.
  - Go out to the Road and back a few times to feel the crossing.
  - His Android is fine; an iPhone too if he can borrow one.
- **Player One feels both tickets after "release"** (`playtest` label). Her link only changes on "release", with both tickets together.

### Branch
`feat/ptl-180-petal-steps`, branched from `staging` after **PTL-197 merges** (PTL-179 and PTL-183 are already merged), and squash-merged back into `staging`. PTL-195 branches from `staging` after this one merges.

### QA
- **Unit tests (`bun test`), PTL-180:**
  - **The place file** has 9 beats. Every voice comes from PTL-179's voice list, none repeats, and the last is `full`. The flavours are known (`wind`, `dove`), and Lavender Rain exists and is playable.
  - **`placeForChapter`:** Chapter 1 → Dawn Garden, Chapter 2 → Petal Steps, Chapter 3 onward → the fallback. (In code these are chapter numbers 0, 1 and 2+.)
  - **`restoredBeats` for Petal Steps** (in code: chapter, stones solved): before Petal Steps → 0; (1, 0) → 0; (1, 5) → 5; (2, 0) → 9; and 9 for any later chapter. Walking all 81 stones never lowers it, and neither do merging two saves or cleaning a damaged one.
  - **Art tags:**
    - every scenery shape in Petal Steps has a beat from 1 to 9 (its own or its group's), and every beat has shapes;
    - each beat's gradients sit inside its tag;
    - every bloom colour used has its `--bloom-*-pale` twin in `styles.css`;
    - there's no raw hex in `petalSteps.ts`;
    - the stones and Petal are never tagged.
  - **Road data:** there are 9 stones, all on the tiers, spaced so their 44 pt tap areas never overlap at the Road view's zoom, and stone 9 sits at the Chime Tree's foot. The mist clearings are on the place.
  - **The Chime Tree drawing:**
    - nine boughs, each with its chime, all on the top tier;
    - the rods are longest at the left and shortest at the right;
    - nothing moves until PTL-195's finale.
  - **Dawn Garden unchanged:** the Home Isle's markup is identical to PTL-197's (a snapshot taken from `staging` after PTL-197 merges).
  - **Budget:** Petal Steps uses no more shapes, and no more animated shapes at beat 9, than the Home Isle (PTL-197's). It has no filters.
  - **Soundscape:**
    - beat 0 is the very soft pad and hushed rain, with no birds;
    - each beat adds exactly its voice;
    - the wind chimes are 2–3 chord tones and the coos are scale tones;
    - all of it is in key for all three playable tracks and every chord.
  - **Clean-up:** crossing back and forth 10 times swaps the bed without leaking anything. The count of live sounds returns to where it started.
  - **The distant isle:** hidden before she reaches Petal Steps; pale at (1, 0); 5 beats awake at (1, 5); full colour from Chapter 3 on (chapter 2 in code).
- **Gate:** `scripts/tk validate`, tk tests, web `bun test`, `bun run typecheck`, `bun run build`, engine tests.
- **Screenshots.** Playwright WebKit with the iPhone 15 Pro profile (393×852, laid over each board), plus Chrome at 375×812 and 430×932. I open each one and compare it with its board.
  - Petal Steps at beats **0, 5 and 9** at dawn (Beat0, Beat5, Main), beat 9 in Moonlight (Moonlight), and beat 0 at night.
  - Beat 9 with a non-default theme chosen, to confirm the world keeps the Blossom look (PTL-197).
  - The beat 8 upward petal-rain.
  - Frames mid-crossing, there and back, plus a Reduce Motion cross-fade.
  - The Home Isle with the distant isle at (1, 0), (1, 5) and Chapter 3 (in code: 2), at dawn and at night (DistantIsle).
  - Petal Steps' postcard in the finale and on its scrapbook page (Postcard).
  - The end of the finale: Petal at the Chime Tree's foot, the Road running on, and Mist Lake named.
  - No console errors.
- **Listen check:** beats 0–9 at Petal Steps, in Lavender Rain and in Dawn Garden's track. I check first with the audio counters, then Brody listens.
  - One new voice per step, fading in on the next bar.
  - Nothing out of key.
  - Rain comes in under the mist during the crossing.
- **WebKit soak** (`web/scripts/soak.ts`, iPhone 15 Pro profile), side by side with staging:
  - **Variant I** (H is the Heart Bloom's): 20 crossings, then idling at Petal Steps beat 9.
  - CPU and memory growth must be no worse than staging's idle on the Isle and its glides (variants D and G).
  - Live sounds stay under about 30.
- **Playtest** (`playtest` label): Brody on the test link, then Player One after the release. "Did it feel like arriving somewhere new? Did the Chime Tree make you smile?"

### Vibe check
- **Girly:** sakura flower tiers, white doves, flower arches, wind chimes, a pressed blossom bookmark.
- **Chill:** soft rain on leaves under lo-fi Lavender Rain, with petals always drifting.
- **Relaxing:** slow colour washes, a crossing of about a second and a half, and every voice fading in on the bar. Nothing loud.
- **Fun:** a whole new place to wake. Petal-rain falls upward. The Chime Tree on the top tier, waiting to sing.
- **Calm risks and how they're handled:**
  - **Travel could feel slow.** The crossing stays under about 1.5 s, the road button is still the direct route, and Reduce Motion cross-fades.
  - **The finale ceremony gets long.** The Chime Tree, the postcard and the next name add up to about 16 s, once every few days, and a tap always moves things along.
  - **Pale has to feel dreamy, not grey.** It uses PTL-179's pearl-pale treatment, and her stones and Petal are always in colour.
  - **No spoilers.** Mist Lake isn't shown before she reaches it, the night secret stays for Christmas, and the mockups stay off her phone.
  - **No new words** apart from Petal's one line, and no counts or badges.

### Decisions (Brody, 2026-11-04: "approve 180 and split it" — the recommended answers; updated 2026-11-05)
- **Split:** this ticket is the place (parts 1–6, estimate 5); **PTL-195** is the arrival and the Chime Tree (parts 7–8, estimate 3, blocked by this one). They reach her **together, in one release**.
- **Look (2026-11-05):** Blossom Isles. The Petal Steps boards are redrawn in Blossom and approved. This ticket builds on PTL-197.
- **The Home Isle's title** stays "Dawn Garden"; the Road shows the place she's travelling.
- **Petal Steps in the distance from home:** yes, waking with her; not tappable until the Sky Chart (PTL-182).
- **Dawn Garden's arch-into-a-bridge moment:** dropped with the other illusions (PTL-196 canceled, Brody 2026-11-04).
- **Petal Steps' night secret** stays native, for Christmas (by key only).
- Labels: `playtest`.


### As built (folded in at the implement pass, 2026-11-07)
Parts 1–6 are built as planned. Where the build settled a detail the plan left open, or differs from it:
- **Where the code lives.**
  - The shared drawing context (id prefix, mirrored light) is `web/src/ui/paint.ts`.
  - The Road's shared parts (stones, mist, clearings) are `web/src/ui/roadArt.ts`.
  - The Road data is `ROADS`, `worldForChapter`, `perchOn`, `stepsUnitPx` and `GATE_PERCH` in `places.ts`.
  - `PETAL_STEPS`, `placeForChapter`, `flavoursAt` and `distantSteps` are in `restore.ts`.
  - Dawn Garden's markup is byte-identical to PTL-197's; full snapshots are in `web/test/fixtures/`.
- **The bed.**
  - A place file may name its own bed (Petal Steps: rain). Otherwise the track's own bed plays, so the Home Isle keeps exactly what it has today.
  - A board keeps the bed of the world it was opened from.
  - A bed change during a track switch waits for the new track. The old bed is stopped and disconnected.
- **The flavours.**
  - `dove` sets the doves' own ambience instead of raising the finches' rate.
  - Rain droplets come at least as often as `drops`. This also adds droplets to Dawn Garden's beats 2–7 when Lavender Rain is playing.
- **The Home Isle in Chapter 2.** All its stones are bloomed and Petal waits by the Gate, as on the DistantIsle board. A finished place's halos stay lit but still (`.passed`), so idle cost matches staging.
- **Dawn Garden's finale.**
  - She now stays on the restored Dawn Garden with the Road onward showing, instead of the old path resetting.
  - Her next stone (or Petal) then crosses to Petal Steps before any board opens, so she sees it pale first.
  - The distant isle appears at the end of that finale.
  - PTL-195 shapes the arrival around this.
- **During an arrival,** the stone's own place holds the Road, because her save has already moved on.
- **The crossing.**
  - Out to Petal Steps it takes 0.62 + 0.88 s; back takes 0.5 + 0.7 s.
  - There is about 0.25 s of empty sky under the mist between the two worlds.
  - Home's words return only as Dawn Garden reappears.
  - With Reduce Motion it's a 0.6 s cross-fade.
  - The Petal Steps drawing (127 KB) is built once, before the first crossing moves.
- **The board deviations** are listed in the handoff README (`design/handoffs/2026-11-05-petal-steps/`). Beyond the plan's six:
  - stone 9 is nudged to (244, 214), as well as stone 6 to (301, 313);
  - light comes from the upper right, so the sun and the Road's light wash move right at Petal Steps;
  - the third lantern and the upper arch are drawn in front of stones 7–8, as on the boards;
  - Petal is drawn at the app's own size.
- **Dev rows.**
  - The Road title names the place Dev · Place shows.
  - A Dev · Isle preview is heard everywhere, and the distant isle follows it.
  - In Chapter 2 onward, Dev · Isle acts on Petal Steps; set Dev · Place to Dawn Garden to preview Dawn Garden.
  - QA hooks: `__petal.cross()` and `__petal.devPlace(id)`.
- **The Chime Tree's boughs** carry `data-b` 1–9 for PTL-195.
- **Numbers (WebKit, the world on screen).**
  - Petal Steps: 367 painted shapes (the Home Isle has 441), 24 loops at beat 9 (Home has 26), 28 gradients, 0 filters, 127 KB of markup.
  - The distant miniature adds 24 shapes to Home.
  - Soak I (20 crossings each way, then idle): memory flat, live sounds peak at 24 and settle at 11.
  - Soak D (idle Home) and G (glides) match staging.
  - Petal Steps idles at about 47% GPU, the same as the Dawn Garden Road always has. In WebKit any motion repaints the whole SVG. Nobody has measured it on her iPhone yet.
- **Listen check (counters).** Each beat changes exactly its own voice, in both Lavender Rain and Dawn Garden's track. Zero notes out of key across all 20 beats. Live sounds peak at 16.
- **After the code review (d6ff752).**
  - "Staying on the finished place" is derived from where she is and her Journey (`stayingIn` in `places.ts`), never stored.
  - An arrival holds the Road for its whole moment; Back and taps wait.
  - The arrival owns the sky's sakura: they join at beat 1's wash.
  - A bed change made while the audio clock is stalled waits until the clock moves, then plays.
  - Dev · Place on the Road swaps the place in place, with no crossing.
  - The VoiceOver label for Petal Steps and the Home title read the one list of place names (`ROAD_PLACES` in `puzzles.ts`), so a rename is one edit.

## Activity

- 2026-11-02 21:48 · game-designer · created in Backlog
- 2026-11-02 21:48 · game-designer · blocked_by: +PTL-179 +PTL-183
- 2026-11-02 21:48 · game-designer · comment: From the world bible (docs/game-design/world-bible.md), written after Brody: 'i really want this to feel like a journey, a magical world.'
- 2026-11-02 21:57 · art-director · comment: v0 mockups: Claude Design 'Petal — World' https://claude.ai/artifact/TfM8mXc4vpcJTfiFqgdoxY (handoff design/handoffs/2026-11-02-petal-world-v0/, exploration — not yet approved).
- 2026-11-04 22:44 · claude · plan written
- 2026-11-04 22:44 · claude · labels: +playtest
- 2026-11-04 22:44 · claude · status: Backlog → Awaiting Approval
- 2026-11-04 22:44 · brody · comment: Brody (2026-11-04): 'approve 180 and split it' — plan approved in chat with the recommended answers (split into PTL-180 the place + PTL-195 the arrival & Endless Stair, released together; a Claude Design pass first; Lavender Rain switch once only from the default track; the arrival stays pale; distant isle visible from home; Dawn Garden's impossible moment → PTL-196; the night secret stays native).
- 2026-11-04 22:44 · brody · status: Awaiting Approval → Ready for Development
- 2026-11-04 22:47 · claude · comment: Design pass started (Brody, 2026-11-04: 'yes, start the design pass'): Claude Design canvas 'Petal — Petal Steps' https://claude.ai/artifact/MTx61uQDVSwW6GPpDdwYbP (private to Brody's account; built on the Petal design system) — artboards: beat 0/5/9 Dawn, beat 9 Moonlight, the Endless Stair ×4, the distant isle from home, the postcard, the arrival storyboard (PTL-195). Brody approves it with one look before PTL-180 builds; the handoff goes into design/handoffs/<date>-petal-steps/ on the ticket's branch.
- 2026-11-05 07:51 · brody · comment: Brody (2026-11-04): no Monument Valley illusions ('no illusions/endless stairs like that'); chose 'The Chime Tree sings' and 'Yes, all of it'. Description and plan rewritten in place: the top terrace's centrepiece is the Chime Tree (a great sakura hung with chimes; stone 9 at its foot; beat 9 wakes it); its song is PTL-195's finale. Dawn Garden's arch-into-a-bridge moment dropped (PTL-196 canceled). Mockups being redrawn on the Petal Steps canvas; plan approval stands.
- 2026-11-05 21:37 · claude · blocked_by: +PTL-197
- 2026-11-05 21:37 · claude · status: Ready for Development → Awaiting Approval
- 2026-11-05 21:37 · claude · comment: Back to Awaiting Approval: Brody picked the Blossom Isles look (2026-11-05), so this plan is being rewritten for it; Petal Steps now builds on PTL-197 (the Blossom reskin of the Home Isle). Mockups: https://claude.ai/artifact/MTx61uQDVSwW6GPpDdwYbP (v9).
- 2026-11-05 22:02 · claude · plan revised
- 2026-11-05 22:02 · claude · comment: Plan rewritten in place for Blossom (2026-11-05): builds on PTL-197's toolkit and bloom colours (no --ps-* family); three flower tiers on one stem, two flights of rounded stone steps, petal waterfall, dew stream, lanterns, two flower arches, the Chime Tree with nine boughs/chimes from BOUGHS; stones re-placed on the tiers; distant isle = a ~two-dozen-shape miniature; 'Dawn Garden unchanged' now means unchanged from PTL-197's drawing. Acceptance and QA points updated to match.
- 2026-11-05 22:11 · brody · comment: Plan approved in chat (2026-11-05: 'commit, approve') — the Blossom rewrite; builds after PTL-197 merges.
- 2026-11-05 22:11 · brody · status: Awaiting Approval → Ready for Development
- 2026-11-07 11:30 · claude · branch: none → feat/ptl-180-petal-steps
- 2026-11-07 15:37 · claude · comment: Implement pass (parts 1–6), on feat/ptl-180-petal-steps off staging 4f7df65. Built by the art director in a worktree; the reviews and checks were run by the orchestrator.

  Commits:
  - d6e3342 nine beats, rain bed, wind chimes and doves; one Road per place
  - d848506 the Road's shared parts draw Dawn Garden unchanged
  - 8b69423 Petal Steps drawn in Blossom (three tiers, the Chime Tree, postcard, distant miniature)
  - 0dbf2e9 the per-place Road: cross there and back, stay after the finale, see it from home
  - 6dcee52 the distant isle reads at quarter size
  - e37dee5 the handoff design/handoffs/2026-11-05-petal-steps/ (11 boards, canvas.json, renders, deviations)
  - 86cc917 Dawn Garden's finale crosses on to Petal Steps; soak variant I; as-built docs (world-bible, audio.md §4c)
  - de77405 a finished place rests quietly; the drawing is built before the crossing moves
  - d6ff752 the code-review fixes

  Gate (on try/web-m1-first-bloom, tree identical to the branch):
  - tracker valid
  - tk 13/13
  - web 419/419 (staging 370)
  - typecheck clean
  - build: 540 KB app · 144 KB css
  - engine 92/92

  Dawn Garden's markup is byte-identical to PTL-197's (snapshot tests, normal and flat).

  Budget (WebKit):
  - Petal Steps: 367 painted shapes (Home 441), 24 loops at beat 9 (Home 26), 28 gradients, 0 filters.
  - Home with the distant miniature: +24 shapes.

  Soak (WebKit, iPhone 15 Pro, 4 min):
  - I: memory flat 193→211 MB, DOM flat, live sounds peak 26, settle 10.
  - D and G match staging, after de77405 stopped a finished place's halos looping.
  - Petal Steps idles at about 46% GPU. That's the same as staging's Dawn Garden Road, because WebKit repaints the whole SVG for any motion. It hasn't been measured on her iPhone; that's the number to watch.

  Listen check (counters): each beat changes exactly its own voice, in Lavender Rain and in Dawn Garden's track. 0 notes out of key across 20 beats. Peak 16 live sounds.

  Screenshots read against the boards:
  - beats 0/5/9 dawn and 9 Moonlight
  - beats 1–9, the upward petals, the mint theme, Moonlight 0
  - the crossing there and back, plus Reduce Motion
  - the distant isle at (1,0), (1,5), (2,0), dawn and night
  - the postcard in the finale and on its scrapbook page
  - the end of the finale
  - Chrome at 375 and 430
  - an arrival and the Dev · Place swaps
  No console errors.

  Calm read: no new words (Petal's line already existed; only the ?dev row labels are new). No badges or counts, no hex in the art, no filters. Reduce Motion cross-fades the crossing and stills every new loop.

  The plan drifted on details; they are folded into the plan's "As built" section. The ones Brody should feel:
  - After Dawn Garden's finale she stays on the restored Dawn Garden, and her next stone crosses to Petal Steps.
  - The Home Isle in Chapter 2 has all its stones bloomed, with Petal waiting by the Gate.

  Ideas noted, not built:
  - A static-scenery layer could cut idle GPU on every place.
  - Staging's Dawn Garden Road light wash has a hard edge at about y=59.
- 2026-11-07 15:37 · claude · comment: /code-review (high) on staging...feat/ptl-180-petal-steps: 9 findings, all fixed in d6ff752. /security-review not needed: no networking, iCloud, file import or personal data.
  - [HIGH] An arrival released `busy` mid-moment, so Back on Petal Steps could cross worlds while the arrival kept playing (and leave a stale "stay"). Fixed: the arrival holds busy for the whole moment and releases it in a finally.
  - [MEDIUM] Returning from a board turned on the sky's sakura before beat 1's wash. Fixed: the arrival owns the sky petals.
  - [MEDIUM, dev only] Dev · Place on the Road crossed through Dawn Garden's gate point on the wrong drawing. Fixed: it swaps the place in place.
  - [MEDIUM] Bed swaps on a stalled audio clock stacked up, one noise bed per crossing. Fixed: the swap waits for the clock to move. New test: 21 changes on a stalled clock leave 1 live bed; the pre-fix code leaves 22.
  - Cleanups:
    - the sky's per-frame closures are hoisted (no allocation per frame);
    - one camTransition helper;
    - the miniature shares trunkD/fallRibbonD with the full drawing (markup byte-identical);
    - the Petal Steps name has a single source (ROAD_PLACES);
    - "stay" is derived (stayingIn), not stored in six places.
  Re-checked after the fixes:
  - web 419/419, typecheck, build
  - soak I and a short D unchanged
  - the crossing, an arrival and the distant isle re-shot and read
- 2026-11-07 15:37 · claude · plan revised
- 2026-11-07 15:37 · claude · status: Ready for Development → In Progress
- 2026-11-07 16:08 · claude · status: In Progress → QA
- 2026-11-07 16:10 · claude · comment: QA gate (Brody: happy, round 5) on the tip rebased onto staging 8df29ae (14027f3): tracker valid · tk 13/13 · web 419/419 · typecheck clean · build 540 KB app / 144 KB css (app-27t81b2v.js, app-eqykw05w.css — byte-identical to the test link Brody tried) · engine 92/92. WebKit (iPhone 15 Pro) screenshots read: Petal Steps beat 0 and 5 at dawn, beat 9 Moonlight with the Road running on, Home at (1,5) with the distant isle half awake. Budget at beat 0: 329 painted shapes, 0 filters. No console errors.
- 2026-11-07 16:10 · claude · status: QA → In Review
- 2026-11-07 16:11 · claude · comment: branch-review · feat/ptl-180-petal-steps @ 14027f3 · no findings
  Reviewed: web/src/ui/home.ts (worlds, crossing, arrival, stay), audio/engine.ts + soundscape.ts (bed swap, wind/dove flavours), restore.ts, places.ts, main.ts, sheets.ts. Skimmed: petalSteps.ts / paint.ts / roadArt.ts / world.ts / canvas.ts (drawing data, covered by the art-tag, budget and byte-identical snapshot tests), styles.css, tests, the handoff bundle (binary renders skipped).
  Kept by design: the finale postcard on Petal Steps flies toward the Home Isle's Teahouse point on the drawing on screen (commented '(toward home)'; Brody tried it).
  Vibe check: girly · chill · relaxing · fun — a whole new flower-tiered place to wake under soft rain and wind chimes; the crossing stays ~1.5 s, Reduce Motion cross-fades, no new words, no failure or pressure.
- 2026-11-07 16:11 · claude · status: In Review → Ready to Merge
- 2026-11-07 16:11 · claude · comment: merged to staging as 8ef563e (Brody: happy, round 5 batch). Playtest on her phone after the one big web release (with PTL-195 and PTL-201).
- 2026-11-07 16:11 · claude · status: Ready to Merge → Done
