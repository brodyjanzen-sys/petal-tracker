---
id: PTL-195
title: "Arriving at Petal Steps & the Endless Stair"
status: Ready for Development
priority: high
project: web
milestone: M1 First Bloom
labels: [design, motion, delight, playtest]
assignee: art-director
estimate: 3
parent: null
blocked_by: [PTL-180]
branch: null
created: 2026-11-04
updated: 2026-11-04
---

## User story

As Player One, I want arriving at Petal Steps to feel like a moment — the Road gliding on, the mist parting, Petal's "Oh — listen…" — and its finale to end on the Endless Stair, a staircase that loops into itself, so a new place feels magical.

## Acceptance criteria

- [ ] The arrival vignette in four beats (Arrival.dc.html): the Road glides on, the mist parts, Petal's one line and the name, her stone glows — once per place, never for a place she has passed
- [ ] The Endless Stair, Petal Steps' impossible moment at its finale: Petal climbs 15 steps round four flights to a climb that sounds endless and loops to its first note, laughs, and a hidden landing slides out
- [ ] Reduce Motion paths for both; it reaches her together with PTL-180 (one release)

## QA test points

- Screenshots: arrival frames 1–4 (dawn + Moonlight), the stair at the foot / mid-climb / laughing / landing open; Reduce Motion; no console errors.
- Vibe: girly · fun — wonder

Split from PTL-180 (Brody, 2026-11-04: "approve 180 and split it").

## Plan

### Approach
**Split from PTL-180 (Brody, 2026-11-04).** PTL-180 builds Petal Steps itself — the place, its nine beats,
the crossing from Dawn Garden and its finale postcard. This ticket adds the two moments that happen only
once: **the arrival** the first time she reaches Petal Steps, and **the Endless Stair** at its finale. It
branches after PTL-180 merges and the two reach her **together, in one release**.

**7. The arrival, in four beats** (*the second ticket, if split*). It comes from the Arrival
storyboard and world-bible §5, and plays **once per place**:
- right after Dawn Garden's finale, instead of naming Petal Steps over Dawn Garden; or
- if she's already partway up Petal Steps when the update arrives, the first time she opens the Road
  there.

The four beats:
1. **The Road glides on** (about 2 s). A layer of sky with a ribbon of golden stepping stones runs
   back into soft clouds and moves toward her. Petal flies ahead trailing light, and the music
   hushes.
2. **The mist parts** (about 1.2 s). Two banks of cloud slide apart to show Petal Steps, pale and
   quiet. It's exactly as awake as she has made it: all pale for a new arrival, or with the beats
   she has already earned in colour.
3. **Petal glances back and says "Oh — listen…".** The name *Petal Steps* rises in Fraunces italic,
   and two notes of the motif play. That's the existing path-song call, so it's always in key.
4. **Her stone glows** with a soft ring, a few petals drift past as a promise of beat ①, and the
   Road's usual controls appear. She taps the stone to play.

It takes about 7 s, and a tap anywhere skips to beat 4. With Reduce Motion it's four cross-fades
and nothing moves. The road layer is built for the arrival and removed afterwards.
- **Lavender Rain arrives with her.** If it's unlocked and she's still on Dawn Garden's track (the
  default), the music fades into Lavender Rain over two bars as the mist parts. That becomes her
  pick: the music box shows it, and one tap switches back. If she has chosen another track herself,
  hers stays.
- **One line per visit stays true.** When the arrival follows Dawn Garden's finale, Petal cheers
  there without words, and "Oh — listen…" is the visit's line. "Shall we go on?" isn't added on
  top.
- **Remembered.** Petal's memory gets a new field, `arrivals`: the furthest place whose arrival
  she's seen. It merges to the highest and is kept in her backup. A place she has already passed
  never gets an arrival.

**8. The Endless Stair, Petal Steps' impossible moment** (*the second ticket, if split*). This
happens at the finale, after the stair washes into colour and before "Oh — it's singing!":
1. The camera eases in on the top terrace.
2. **Petal hops up the stair** one step at a time, all the way round the four flights. That's 15
   hops on the beat, about 6 s.
   - Each step lights softly as Petal lands on it.
   - Each hop plays the next note up the scale, on two quiet voices an octave apart that fade into
     each other as they climb.
   - So the tune keeps rising and yet arrives back where it began: the stair *sounds* endless too.
     (This is a Shepard climb. 15 steps is three times round the five-note scale, so the last note
     is the first one again.)
   - It's in key, on the beat, on the track's bell voice.
3. **Petal arrives at the bottom, which is the top.** It stops, looks at her and laughs: a
   loop-de-loop, a puff of light motes, its little rising "look!" notes, and a blush.
4. **A hidden landing slides out** of the stair's side: three slabs with a soft spring. Then the
   golden trail draws itself from the landing off into the mist, toward the next isle.

It takes about 9 s, and a tap moves it along. It stays cheap on an iPhone:
- one small flight using Petal's existing movement;
- 15 step-lights switched on in time with the notes;
- three slabs that move once, and one line that draws itself;
- no work every frame and no blur.

About 30 light notes play over 6 s, with roughly 5 sounding at once, and each cleans itself up.
With Reduce Motion the steps light up in turn and Petal fades from the foot to the top, with the
same sound.

### Files / areas
- `web/src/ui/arrival.ts` (new): the four beats, the road layer (built, then removed), skipping,
  Reduce Motion.
- `web/src/ui/moments.ts` (new): each place's impossible moment; `endlessStair()`.
- `web/src/ui/petalSteps.ts`: the stair's 15 perches and the hidden landing.
- `web/src/petal.ts`: the `arrivals` memory (cleaning and merging, inside the existing Petal save)
  and the `listen` line.
- `web/src/audio/engine.ts`: `endlessClimb()`, the Shepard climb on light voices.
- `web/src/ui/home.ts`: when the arrival plays; Lavender Rain on arrival; the finale calling the
  Endless Stair.
- `web/src/strings.ts`: `S.petal.listen` ("Oh — listen…").
- `web/src/main.ts` and `web/src/ui/sheets.ts`: `__petal.arrival()` and `__petal.stair()`, plus Dev
  replay rows. Neither touches the save.
- `web/src/styles.css`; `web/scripts/soak.ts` (arrival and stair replayed 10 times);
  `web/test/moments.test.ts` (new); `web/test/petal.test.ts` and `web/test/audio-lifetime.test.ts`
  (extended).

### Design source
The Claude Design pass made for PTL-180 (`design/handoffs/<date>-petal-steps/`): the Arrival
artboard (`design/handoffs/2026-11-02-petal-world-v0/Arrival.dc.html`, refined) and the Endless Stair in four frames.
**Deviations:** arrival beat 4's tree stays pale (decided below); blurred clouds become soft gradient clouds (no blur on iPhone).

### Non-code steps
- **Try-it** on the test link with `?dev`: use the Dev rows to replay the arrival and the Endless Stair; his
  Android is fine, an iPhone too if he can borrow one.
- **Player One feels it after "release"** (`playtest`), together with PTL-180 — her link only changes on
  "release", with both tickets in it.

### Branch
`feat/ptl-195-arrival-endless-stair`, branched from `staging` after **PTL-180 merges**; squash-merged
back into `staging`.

### QA
- **Unit tests (`bun test`):**
  - **`arrivals`:** the arrival plays once per place, never for a place she has passed, and merges
    to the highest. Cleaning a damaged save never breaks it.
  - **"Oh — listen…"** is 6 words or fewer.
  - **The climb:** 15 notes, each one scale step higher than the last. Every note is a scale tone,
    the last note is the first again, and the blended pitch never steps down.
  - **Within limits:** the climb stays inside the voice limit and cleans itself up.
  - **The stair's perches** form a closed loop.
  - **The Lavender Rain switch** happens only from the default track, and only when it's unlocked.
- **Gate:** `scripts/tk validate`, tk tests, web `bun test`, `bun run typecheck`, `bun run build`,
  engine tests.
- **Screenshots** (Chrome at 375×812 and 430×932, each opened and compared with the handoff): arrival
  frames 1–4 at dawn; frame 3 in Moonlight; the arrival with Reduce Motion; the Endless Stair at the foot,
  mid-climb, back at the start laughing, and with the landing open; the stair with Reduce Motion. No
  console errors.
- **Listen check:** the climb sounds endless and gentle; every note in key; Lavender Rain arrives only by
  the rule above.
- **WebKit soak** (`web/scripts/soak.ts`, iPhone 15 Pro profile): the arrival and the stair replayed 10
  times — the page's element count comes back to where it started, and live sounds stay bounded.
- **Playtest** (`playtest` label): Brody on the test link, then Player One after the release. "Did it
  feel like arriving somewhere new? Did the stair make you smile?"

### Vibe check
- **Girly:** a pink-arched place revealed through parting mist; Petal's soft "Oh — listen…".
- **Fun:** a staircase that loops into itself, sounds endless, and Petal laughs about it; a hidden landing.
- **Relaxing:** slow reveals, every sound in key and faded in; a tap always moves things along.
- **Calm risks:** the finale gets long (stair + postcard + next name ≈ 15 s, once every few days; a tap moves it
  on); Reduce Motion: the steps light in turn and Petal fades foot → top, same sound.

### Decisions (Brody, 2026-11-04: "approve 180 and split it" — the recommended answers)
- **Lavender Rain on arrival:** switch once, only if she's still on the default track (Dawn Garden) and Lavender
  Rain is unlocked; her own choice of track always stays.
- **The arrival frame's one tree in colour:** not kept — the place stays all pale (PTL-179's beat-0 rule), with a
  few drifting petals as the welcome; the tree wakes at its stone.
- **Already partway up Petal Steps when this ships:** the arrival plays the first time she opens the Road there,
  with the beats she has earned already in colour; already past it → no arrival (the back-filled postcard, and
  the distant isle).
- **Two lines in a row** at Dawn Garden's finale and the arrival: skip "Oh — it's singing!" when the arrival
  follows, so "Oh — listen…" is that visit's one line.
- Design source: the same Claude Design pass as PTL-180 (the Arrival artboard + the Endless Stair frames).
- Labels: `playtest`.

## Activity

- 2026-11-04 22:43 · claude · created in Backlog
- 2026-11-04 22:44 · claude · plan written
- 2026-11-04 22:44 · claude · status: Backlog → Awaiting Approval
- 2026-11-04 22:44 · brody · comment: Brody (2026-11-04): 'approve 180 and split it' — plan approved in chat with the recommended answers (split into PTL-180 the place + PTL-195 the arrival & Endless Stair, released together; a Claude Design pass first; Lavender Rain switch once only from the default track; the arrival stays pale; distant isle visible from home; Dawn Garden's impossible moment → PTL-196; the night secret stays native).
- 2026-11-04 22:44 · brody · status: Awaiting Approval → Ready for Development
