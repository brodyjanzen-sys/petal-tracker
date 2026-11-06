---
id: PTL-180
title: "Petal Steps: the second isle"
status: Awaiting Approval
priority: high
project: web
milestone: M1 First Bloom
labels: [design, feature, delight, playtest]
assignee: art-director
estimate: 5
parent: null
blocked_by: [PTL-179, PTL-183, PTL-197]
branch: null
created: 2026-11-02
updated: 2026-11-05
---

## User story

As Player One, I want to cross the bridge from Dawn Garden into Petal Steps and wake it up — blossoms, lanterns, doves and a great sakura that sings — the Chime Tree.

## Acceptance criteria

- [ ] Petal Steps isle per world-bible §3.2: look, palette, Lavender Rain + ambience, 9 restore beats (PTL-179's beats file), inhabitants, keepsake
- [ ] The crossing from Dawn Garden through the Gate on every visit (under ~1.5 s; Reduce Motion cross-fade); Dawn Garden's drawing unchanged
- [ ] Postcard on finale (with PTL-183's scrapbook); after the finale she stays on the restored Petal Steps with the Road running on into the mist
- [ ] Petal Steps seen in the distance from the Home Isle, waking with her (not tappable until PTL-182)
- [ ] Split (Brody, 2026-11-04): the arrival vignette and the Chime Tree's finale are PTL-195; both reach her in one release

## QA test points

- Screenshots: beats 0/5/9 (dawn + Moonlight), the crossing there and back, the distant isle from home, the finale postcard; WebKit beats 0/9; no console errors.
- Vibe: girly · fun

## Plan

### Approach
Today every chapter after Dawn Garden borrows the Home Isle's path with its colours shifted. With
this ticket, Chapter 2 becomes a real place: **Petal Steps**, a cliff of blossom terraces with stone
lanterns, a stream, wind chimes and a great sakura hung with chimes — the Chime Tree. She crosses from Dawn Garden
through the Gate and the mist parts. She finds the place pale and quiet, then wakes it one stone at
a time to Lavender Rain, soft rain on leaves and wind chimes, until the Chime Tree sings at the finale.

**Split (Brody, 2026-11-04).** This ticket is **Petal Steps, the place** (parts 1–6 below, estimate 5).
**PTL-195 · Arriving at Petal Steps & the Chime Tree** (parts 7–8 of the original plan, estimate 3) is
blocked by this one. The arrival and the Chime Tree's song happen only once each, so she must never reach
Petal Steps on a build that has the place but not its ceremony: the two reach her **together, in one release**.

**1. Places become real: one Road, a world for each place.**
- **Dawn Garden stays exactly as it is.** The Home Isle is still home and the hub, and its Journey
  path is unchanged. A test checks that its drawing comes out byte-for-byte the same.
- Each place on the Road gets its own drawing, called its *world*: its isle, its nine stones, where
  its mist clears and where Petal hovers. The parts every place shares move out of `world.ts` into
  a shared builder that reads each place's data (`ROADS` in `places.ts`). Those parts are the
  stones, the lit trail, the mist veil and its nine clearings, and PTL-179's colour washes. Dawn
  Garden's data is today's numbers, moved but not changed.
- Her Journey decides which world the Road shows:
  - Chapter 1 shows Dawn Garden's own path.
  - Chapter 2 shows Petal Steps.
  - Chapter 3 onward keeps today's fallback (Dawn Garden's path with its colours shifted) until
    Mist Lake (PTL-181) and the other places are drawn.
- **Only one world is ever drawn on screen.** Petal Steps is built the first time it's needed. It's
  `display:none` whenever she isn't there, and Dawn Garden is hidden while she is (PTL-188 rule).
- **Petal stays one creature**, carried across under the mist, so its naps, glances and flights
  keep working.

**2. The crossing: Dawn Garden to Petal Steps, on every visit.** This happens when she taps the
Gate, the road button or Petal while she's in Chapter 2:
1. The camera glides toward the Gate and Petal flies ahead through the arch (about 0.6 s).
2. A soft mist sweeps across, using the existing hush and wisps (no blur). Under it, Dawn Garden
   goes and Petal Steps comes, and the fountain fades into soft rain on leaves.
3. Petal Steps rises into view from just below, as if the Road has reached its foot. The camera
   settles on the stairway path, and the stones wake one by one, singing as they do today.

The whole crossing takes about 1.5 s, close to today's 1.05 s zoom onto the path. Going back
reverses it in about 1.2 s and lands on the whole Home Isle. With Reduce Motion it's a 0.6 s
cross-fade. When she comes back from a board she's simply on Petal Steps, with no crossing. The
very first visit plays the full arrival instead (part 7).

**3. How Petal Steps looks** (world-bible §3.2).

*Composition:* the same 393×560 frame as the Home Isle, so the camera code is shared.
- A tall cliff with three terraces climbing from front-left to back-right, joined by warm grey stone
  stairways.
- Two soft pink arches: a low one over the first stair, and a high one that holds the wind chime.
- Three stone lanterns along the stairs.
- Round blossom trees: a big one front-left, one on the middle terrace, and small ones at the back.
- A stream from a spring by the high arch, running beside the stairs down to a little pool.
- A waterfall of petals spilling off the right-hand cliff into the clouds.
- On the top terrace, **the Chime Tree**: a great sakura with wind chimes hanging from its seven
  branches — the place's centrepiece (Brody, 2026-11-04: no impossible-geometry illusions; the Endless
  Stair is gone). Drawn from data so PTL-195 can open its branches one by one.

The Road arrives at the bottom left, from Dawn Garden. Its nine stones climb the stairs, and the
ninth waits at the foot of the Chime Tree. Plenty of sky stays open around the cliff, like a
print. The Chime Tree is the focal point in the upper-right third, and the petal-fall leads the
eye back down to the path.

*Light:* **late morning, from the upper right.** Dawn Garden's sun is low and comes from the left.
Here the faces turned to the right are the bright ones, so the hour moves on as the journey does.

*Colours:* the starting values are below. The Claude Design pass settles the final ones, and the
Moonlight values turn it into a night place on their own.

| Role | Day (same in all five themes) | Moonlight |
|---|---|---|
| Stone: lit face / shade / deep cliff | `#EDE3E1` / `#D8CACB` / `#B4A3AA` (warm grey with a hint of mauve) | `#5A5290` / `#463F7C` / `#2E2958` |
| Blossom / highlight / white blossom | `--blush` / `--blush-soft` / `#FFF7F8` | `--blush` (night) / `#F3CCE0` / `#E6DBFF` |
| Arch / its shade | `#F2BCCB` / `#DFA3B6` | `#B98AA6` / `#8F6A92` |
| Trunk | `#9E7B8E` | `#7A5F86` |
| Lantern light · water · moss · chime cords | existing `--gold` · `--mist` · `--mint`/`--leaf` · `--lavender` | the same tokens' night values |

Sakura pink is the accent, not the whole wash. Most of the area is warm grey stone and white
blossom, so it reads pastel and calm, never too sweet. Plum ink appears only in tiny details like
eyes and cords. Every colour is a token in `styles.css` (`--ps-*`) with a pale twin from PTL-179.
There's no hex in the art file.

**4. The nine beats, as data for PTL-179's beats file.** They go in
`audio/places/petal-steps.json`: Chapter 2, signature track Lavender Rain, ambience "rain". Petal
Steps uses the same nine voices as Dawn Garden in its own order. Two new *flavours* make them sound
like this place: wind chimes and doves.

| Beat | Magic that returns (new art) | Colour comes back to | Voice that joins |
|---|---|---|---|
| 0 | — | nothing yet: the whole place is pale | the hushed bed: a very soft pad and soft rain on leaves, far off |
| 1 | petals begin to drift: the petal-fall starts and a few sakura petals join the sky | the low blossom bushes by the first stones, and the petal-fall | the pad warms |
| 2 | the first blossom tree wakes (its canopy puffs open) | the big tree, front-left | the arpeggio, one note a beat on the track's pluck (Rhodes in Lavender Rain) |
| 3 | the stone lanterns warm | the three lanterns and the lower stairway's stone | soft bass |
| 4 | a stream finds its way down the steps | the stream, its channel, the little pool and the low terrace | water: the rain comes close, droplets on scale notes |
| 5 | the wind chimes sing, swaying under the high arch | both arches and the chime | bells, *wind* flavour: two or three chord tones tumbling together now and then, like a breeze through glass |
| 6 | two white doves return to the low arch | the middle terrace and the second tree | birds, *dove* flavour: a soft, low two-note coo on scale tones |
| 7 | moss greens the terraces, and two sparrows hop in it | every terrace top and the moss | piano answers (Rhodes in Lavender Rain) |
| 8 | the petal-rain falls **upward** for a breath: the sky's petals and the petal-fall rise for about 3 s, then settle | the upper cliff, the far trees and the high terrace | the melody: the track's motif comes back |
| 9 | the Chime Tree | the Chime Tree on the top terrace, then the last mist lifts → **full colour** | the full track |

- **The inhabitants** are the doves (⑥) and the sparrows (⑦). They're small and simple and never
  ask for anything.
- **The place's own sound.** Its bed is rain on leaves: the engine's existing rain sound, hushed at
  beat 0 and close from ④. The wind chimes join at ⑤. As PTL-179 set out, the bed belongs to the
  *place*:
  - She hears rain at Petal Steps and on its Journey boards.
  - The Home Isle, Today and the Teahouse keep Dawn Garden's fountain and finches.
  - The voices play in whatever track she's chosen, always in key.
- **Cheap by design** (the iPhone rules from v0.2.1/v0.2.2):
  - The drifting and upward petals use the sky canvas, which already runs every frame, so they add
    nothing to the page.
  - The petal-fall and the stream use the dashed flowing line that Dawn Garden's stream already
    uses.
  - The lanterns pulse like the existing glows. The chime's sway and the doves are small moving
    loops.
  - No blur, no filters, no colour values changed every frame.
  - A test keeps Petal Steps' drawing within the Home Isle's counts of shapes and animations.

**5. What she sees on the Home Isle afterwards.**
- **Petal Steps in the distance.** Once she has reached it, Petal Steps floats far off in the sky
  beyond the Gate as a small, simple isle of about a dozen shapes.
  - It starts misty and pale and takes its colour as she wakes it. It uses the same pale and awake
    classes, switched once per beat.
  - After its finale it's in full colour, with tiny lanterns lit at night.
  - It can't be tapped yet. The Sky Chart (PTL-182) adds "glide over and admire it".
  - Nothing appears before she gets there, so nothing is spoiled.
- **The titles.** The Home Isle's title says **Dawn Garden**, the place she's looking at. The
  Road's title says where she's travelling. Today the Home Isle shows the current chapter's name.
- **The scrapbook.** The Teahouse scrapbook gains Petal Steps' postcard and the pressed blossom
  bookmark (part 6, PTL-183).

**6. The finale and the postcard** (with PTL-183). At stone 9:
1. The stone blooms and the path sings (as now).
2. The Chime Tree washes into colour (its song is PTL-195's), the last mist lifts, and the full track comes in on the
   downbeat (PTL-179).
3. Petal cheers and says "Oh — it's singing!".
4. **Petal Steps' postcard** slides in, using PTL-183's moment. Its picture is the restored Petal
   Steps from the same drawing, cropped to the Chime Tree and the blossom trees under a
   late-morning sky. It goes in PTL-183's list of postcard pictures.
5. Mist Lake's name appears.

**New:** after the finale she stays on Petal Steps, now restored. Petal waits at the foot of the
Chime Tree, and the golden trail runs off the top terrace into the mist, so the Road visibly continues
from here. Her next stone opens Mist Lake's first puzzle.

Until PTL-195 lands, this finale has no climb. That's why the two release
together.

**Out of scope:**
- **Petal Steps' night secret** stays for Christmas (world-bible §7; referred to only by its key, S6
  in `secrets.md`).
- **The once-per-place lore line** found in the world.
- **Doves visiting the Home Isle.** That's PTL-179's "friends return" follow-up.
- **Dawn Garden's arch-into-a-bridge moment** — dropped (Brody: no illusions; PTL-196 canceled). It isn't built for the
  web yet, so it becomes a new Backlog ticket.
- **Mist Lake** (PTL-181) and **the Sky Chart** (PTL-182). This ticket builds the per-place Road
  both of them reuse, and doesn't do their work.

### Files / areas
- `audio/places/petal-steps.json` (new): Chapter 2, Lavender Rain, ambience "rain", the nine beats
  (name, voice, flavour). It's shared data, so the native app can read it at Christmas.
- `web/src/restore.ts` (from PTL-179): load Petal Steps; `placeForChapter(chapter)`; voice flavours.
- `web/src/audio/soundscape.ts` (from PTL-179): the `wind` and `dove` flavours; the place's bed.
- `web/src/audio/engine.ts`:
  - wind-chime clusters and dove coos on the light voices (inside the 48-voice limit);
  - the bed follows the place: a slow cross-fade, with the old bed stopped and disconnected, the
    same way a track change swaps it today.
- `web/src/places.ts`: `ROADS` for each place: stones, path focus, mist clearings, outline and
  Petal's perches. Dawn Garden's values are today's numbers.
- `web/src/ui/world.ts`: the shared world builder (stones, trail, veil and clearings, Petal layer,
  `applyWorld`) fed by a place's data. Dawn Garden's output doesn't change. Also the spot for the
  distant isle on the Home Isle.
- `web/src/ui/petalSteps.ts` (new): the drawing.
  - Terraces, stairs, arches, lanterns, trees, stream, petal-fall, moss, chime, doves and sparrows.
  - The Chime Tree (seven branches with their chimes, from data).
  - Every scenery shape is tagged with its beat (`data-rg`).
  - `petalStepsMini()` draws the distant isle and `petalStepsPicture()` the postcard picture.
- `web/src/ui/home.ts`:
  - `road()`, which picks the world the Road shows;
  - the crossing there and back, with Petal carried across;
  - `enterJourney` / `playStone` / `arrive` working on that world;
  - the finale staying on Petal Steps;
  - the Home Isle's title and the distant isle's beats.
- `web/src/ui/canvas.ts`: `SKY.place()` adds sakura petals at Petal Steps from beat 1;
  `SKY.lift(s)` does the upward breath at beat 8. No new work each frame.
- `web/src/ui/postcard.ts` (from PTL-183): register Petal Steps' picture.
- `web/src/styles.css`: the `--ps-*` tokens (day and Moonlight) and their pale twins; Petal Steps'
  shapes and loops; the crossing; Reduce Motion.
- `web/src/strings.ts`: the "Petal Steps" VoiceOver label for its world; dev row labels.
- `web/src/main.ts`: QA hooks. PTL-179's `__petal.worldBeat(n)` now acts on the place on the Road;
  new `__petal.cross()`.
- `web/src/ui/sheets.ts`: a **Dev · Place** row (Dawn Garden / Petal Steps), shown only with `?dev`.
  It never touches the save.
- `web/scripts/soak.ts`: variant H, 20 crossings and then idling on Petal Steps at beat 9.
- `web/test/petalSteps.test.ts` (new); `web/test/places.test.ts`, `web/test/restore.test.ts` and
  `web/test/audio-lifetime.test.ts` (extended).
- `docs/game-design/world-bible.md` (a "§3.2 as built" note), `docs/game-design/audio.md` (the two
  flavours), `docs/devlog.md`.
- `design/prompts/09-petal-steps.md` and `design/handoffs/<date>-petal-steps/` (the Claude Design
  pass).

### Design source
**What exists:**
- `design/handoffs/2026-11-02-petal-world-v0/Arrival.dc.html` is the four-beat arrival, set at
  Petal Steps. It's the source for part 7, and approving PTL-179 already made it the reference for
  pale versus colour.
- `Main.dc.html` (the Sky Chart) shows Petal Steps in miniature: its outline, pink stone and blossom
  slabs. It's the source for the distant isle.
- World-bible §3.2 gives the content.

**What's missing:** Petal Steps up close (the Road view), its night look, the Chime Tree and the
crossing. The handoff README listed the places' finale moments under "Not made yet".

**Recommendation: a Claude Design pass first, done by me (art director) while PTL-179 and PTL-183
are being built.** This ticket has to wait for them anyway, so the pass costs no calendar time.

Artboards:
- **(a)** the Road view at beats 0, 5 and 9 at dawn;
- **(b)** beats 0 and 9 in Moonlight;
- **(c)** the Chime Tree in four frames (PTL-195's finale);
- **(d)** the Home Isle with Petal Steps in the distance, pale and restored;
- **(e)** the postcard crop.

The prompt goes in `design/prompts/09-petal-steps.md`, built on the World v0 canvas and the Petal
Design System. The handoff goes in `design/handoffs/<date>-petal-steps/`. Brody looks at it once
and approves it. That bundle, plus Arrival and Main, becomes the design source.

Why: this is the biggest new piece of art since the Isle, the Chime Tree is the place's centrepiece,
and changing a mockup is cheaper than rounds of code at the try-it stop. The fallback, if Brody
would rather skip it: draw in the World style from the colours above and judge it at the try-it
stop, the way PTL-177 and PTL-183 did.

**Known deviations:**
1. Arrival beat 4 shows one tree already in colour. Here the place stays pale until stone 2 wakes
   that tree, as PTL-179 has it (beat 0 is all pale). A few drifting petals are the welcome
   instead.
2. The artboards paint a pale sky. The sky stays the theme's own (PTL-179, deviation 2).
3. The artboards' blurred clouds become soft gradient clouds, because the iPhone rule is no blur.
4. Main's ribboned cloud wall is gone (Brody: "open it all").

**Keep these mockups away from Player One.** The place is meant to be a surprise on her journey.

### Non-code steps
- **Brody: where is she on the Road?** Peek at the dots under the road button on her phone, without
  asking her. If she's within a few days of finishing Petal Steps, we bring this pair (and PTL-181)
  forward.
- **Brody: answer the open questions below**, then look at the Claude Design handoff (one link) and
  approve it before work starts.
- **Try-it, for each ticket,** on the test link with `?dev`:
  - In Settings, set **Dev · Place** to Petal Steps and step **Dev · Isle** from 0 to 9. Listen for
    about 20 s at each step, on the phone speaker and on headphones.
  - Go out to the Road and back a few times to feel the crossing.
  - His Android is fine; an iPhone too if he can borrow one.
- **Player One feels both tickets after "release"** (`playtest` label). Her link only changes on
  "release", with both tickets together.

### Branch
`feat/ptl-180-petal-steps`, branched from `staging` after **PTL-179 and PTL-183 are merged**, and
squash-merged back into `staging`. PTL-195 branches from `staging` after this one merges.

### QA
- **Unit tests (`bun test`), PTL-180:**
  - **The place file** has 9 beats. Every voice comes from PTL-179's voice list, none repeats, and
    the last is `full`. The flavours are known (`wind`, `dove`), and Lavender Rain exists and is
    playable.
  - **`placeForChapter`:** Chapter 1 → Dawn Garden, Chapter 2 → Petal Steps, Chapter 3 onward →
    the fallback. (In code these are chapter numbers 0, 1 and 2+.)
  - **`restoredBeats` for Petal Steps** (in code: chapter, stones solved): before Petal Steps → 0;
    (1, 0) → 0; (1, 5) → 5; (2, 0) → 9; and 9 for any later chapter. Walking all 81 stones never
    lowers it, and neither do merging two saves or cleaning a damaged one.
  - **Art tags:**
    - every scenery shape in Petal Steps has a beat from 1 to 9, and every beat has shapes;
    - every colour token used has a pale twin in `styles.css`;
    - there's no raw hex in `petalSteps.ts`;
    - the stones and Petal are never tagged.
  - **Road data:** there are 9 stones, all inside the outline, spaced so their 44 pt tap areas never
    overlap, and stone 9 sits at the Chime Tree's foot. The mist clearings are inside the
    outline.
  - **The Chime Tree drawing:** seven branches, each with its chime, all on the top terrace; nothing
    moves until PTL-195's finale.
  - **Dawn Garden unchanged:** the Home Isle's drawing is identical to before the refactor.
  - **Budget:** Petal Steps uses no more shapes, and no more animated shapes at beat 9, than the
    Home Isle.
  - **Soundscape:**
    - beat 0 is the very soft pad and hushed rain, with no birds;
    - each beat adds exactly its voice;
    - the wind chimes are 2–3 chord tones and the coos are scale tones;
    - all of it is in key for all three playable tracks and every chord.
  - **Clean-up:** crossing back and forth 10 times swaps the bed without leaking anything. The
    count of live sounds returns to where it started.
  - **The distant isle:** hidden before she reaches Petal Steps; pale at (1, 0); 5 beats awake at
    (1, 5); full colour from Chapter 3 on (chapter 2 in code).
- **Gate:** `scripts/tk validate`, tk tests, web `bun test`, `bun run typecheck`, `bun run build`,
  engine tests.
- **Screenshots.** Chrome at 375×812 and 430×932. I open each one and compare it with the handoff.
  - Petal Steps at beats **0, 5 and 9** at dawn, and beats 0 and 9 in Moonlight.
  - Beat 9 in the mint theme, to check the pink against a green sky.
  - The beat 8 upward petal-rain.
  - Frames mid-crossing, there and back, plus a Reduce Motion cross-fade.
  - The Home Isle with the distant isle at (1, 0), (1, 5) and Chapter 3 (in code: 2), at dawn and
    at night.
  - Petal Steps' postcard in the finale and on its scrapbook page.
  - The end of the finale: Petal at the Chime Tree's foot and Mist Lake named.
  - **WebKit** (Playwright) at beats 0 and 9, to prove the pale colours render in Safari's engine.
  - No console errors.
- **Listen check:** beats 0–9 at Petal Steps, in Lavender Rain and in Dawn Garden's track. I check
  first with the audio counters, then Brody listens.
  - One new voice per step, fading in on the next bar.
  - Nothing out of key.
  - Rain comes in under the mist during the crossing.
- **WebKit soak** (`web/scripts/soak.ts`, iPhone 15 Pro profile), side by side with staging:
  - **Variant I** (H is the Heart Bloom's): 20 crossings, then idling at Petal Steps beat 9. CPU and memory growth must be
    no worse than staging's idle on the Isle and its glides (variants D and G). Live sounds stay
    under about 30.
    where it started, and live sounds stay bounded.
- **Playtest** (`playtest` label): Brody on the test link, then Player One after the release. "Did
  it feel like arriving somewhere new? Did the Chime Tree make you smile?"

### Vibe check
- **Girly:** sakura blossom, white doves, pink arches, wind chimes, a pressed blossom bookmark.
- **Chill:** soft rain on leaves under lo-fi Lavender Rain, with petals always drifting.
- **Relaxing:** slow colour washes, a crossing of about a second and a half, and every voice fading
  in on the bar. Nothing loud.
- **Fun:** a whole new place to wake. Petal-rain falls upward. The Chime Tree on the top terrace, waiting to sing.
- **Calm risks and how they're handled:**
  - **Travel could feel slow.** The crossing stays under about 1.5 s, the road button is still the
    direct route, and Reduce Motion cross-fades.
  - **The finale ceremony gets long.** The Chime Tree, the postcard and the next name add up to about
    15 s, once every few days, and a tap always moves things along.
  - **Pale has to feel dreamy, not grey.** It uses PTL-179's pearl-pale treatment, and her stones
    and Petal are always in colour.
  - **No spoilers.** Mist Lake isn't shown before she reaches it, the night secret stays for
    Christmas, and the mockups stay off her phone.
  - **No new words** apart from Petal's one line, and no counts or badges.

### Decisions (Brody, 2026-11-04: "approve 180 and split it" — the recommended answers)
- **Split:** this ticket is the place (parts 1–6, estimate 5); **PTL-195** is the arrival and the Chime Tree
  (parts 7–8, estimate 3, blocked by this one). They reach her **together, in one release**.
- **Design source:** an art-director **Claude Design pass first** (the Road view at beats 0/5/9, Moonlight,
  the Chime Tree in four frames, the distant isle, the postcard crop); Brody approves it with one look
  before building. Mockups stay off her phone.
- **The Home Isle's title** stays "Dawn Garden"; the Road shows the place she's travelling.
- **Petal Steps in the distance from home:** yes, waking with her; not tappable until the Sky Chart (PTL-182).
- **Dawn Garden's arch-into-a-bridge moment:** dropped with the other illusions (PTL-196 canceled, Brody 2026-11-04).
- **Petal Steps' night secret** stays native, for Christmas (by key only).
- Labels: `playtest`.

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
