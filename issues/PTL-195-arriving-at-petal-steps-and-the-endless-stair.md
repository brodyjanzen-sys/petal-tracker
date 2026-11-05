---
id: PTL-195
title: "Arriving at Petal Steps & the Chime Tree"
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
updated: 2026-11-05
---

## User story

As Player One, I want arriving at Petal Steps to feel like a moment — the Road gliding on, the mist parting, Petal's "Oh — listen…" — and its finale to end with the Chime Tree singing — a great sakura whose branches open one by one, each ringing a note of the place's melody — so a new place feels magical.

## Acceptance criteria

- [ ] The arrival vignette in four beats (Arrival.dc.html): the Road glides on, the mist parts, Petal's one line and the name, her stone glows — once per place, never for a place she has passed
- [ ] The Chime Tree sings, Petal Steps' finale moment: its branches open one by one, each wind chime ringing a note of the place's melody (in key, resolving on the tonic); Petal's loop of joy; the petals lift and drift down the Road toward Mist Lake — no impossible-geometry illusions (Brody, 2026-11-04)
- [ ] Reduce Motion paths for both; it reaches her together with PTL-180 (one release)

## QA test points

- Screenshots: arrival frames 1–4 (dawn + Moonlight), the Chime Tree in colour / branches opening / full bloom with Petal's loop / petals drifting down the Road; Reduce Motion; no console errors.
- Vibe: girly · fun — wonder

Split from PTL-180 (Brody, 2026-11-04: "approve 180 and split it").

## Plan

### Approach
**Split from PTL-180 (Brody, 2026-11-04).** PTL-180 builds Petal Steps itself — the place, its nine beats,
the crossing from Dawn Garden and its finale postcard. This ticket adds the two moments that happen only
once: **the arrival** the first time she reaches Petal Steps, and **the Chime Tree** singing at its finale. It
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

**8. The Chime Tree sings — Petal Steps' finale moment** (Brody, 2026-11-04: no impossible-geometry
illusions; Monument Valley is a mood and music reference only. The Endless Stair is gone.) At stone 9, after
the tree washes into colour and before "Oh — it's singing!":
1. The camera eases in on the top terrace, where the great sakura — **the Chime Tree** — stands with wind
   chimes hanging from its branches.
2. **The branches open one by one** (seven branches, about 5 s). Each unfurls its blossom, and its chime
   rings one note of Petal Steps' melody: the place's motif, in key, on the beat, on the track's bell voice,
   every note a chord tone so the phrase always resolves.
3. **Full bloom.** The last branch completes the phrase on the tonic; Petal does its little loop of joy at
   the tree's foot (a puff of light motes, its rising "look!" notes, a blush).
4. **The petals lift** off the tree and drift down the Road into the mist toward Mist Lake — the way on;
   the golden trail follows them.

It takes about 8 s, and a tap moves it along. It stays cheap on an iPhone: seven one-off branch blooms
(transform/opacity on a few groups), about 7 chime notes with soft harmonies (roughly 5 sounding at once,
each cleaning itself up), petals on the shared FX canvas; no work every frame and no blur. With Reduce
Motion the branches cross-fade into bloom in turn, with the same chimes, and the petals fade along the Road.

### Files / areas
- `web/src/ui/arrival.ts` (new): the four beats, the road layer (built, then removed), skipping,
  Reduce Motion.
- `web/src/ui/moments.ts` (new): each place's finale moment; `chimeTree()`.
- `web/src/ui/petalSteps.ts`: the Chime Tree's seven branches and chimes (drawn by PTL-180), their bloom states and Petal's perch at the tree's foot.
- `web/src/petal.ts`: the `arrivals` memory (cleaning and merging, inside the existing Petal save)
  and the `listen` line.
- `web/src/audio/engine.ts`: `chimePhrase()`, the place's motif on the bell voice, one chord-tone note per branch, resolving on the tonic.
- `web/src/ui/home.ts`: when the arrival plays; Lavender Rain on arrival; the finale calling the
  Chime Tree.
- `web/src/strings.ts`: `S.petal.listen` ("Oh — listen…").
- `web/src/main.ts` and `web/src/ui/sheets.ts`: `__petal.arrival()` and `__petal.chimeTree()`, plus Dev
  replay rows. Neither touches the save.
- `web/src/styles.css`; `web/scripts/soak.ts` (arrival and the Chime Tree replayed 10 times);
  `web/test/moments.test.ts` (new); `web/test/petal.test.ts` and `web/test/audio-lifetime.test.ts`
  (extended).

### Design source
The Claude Design pass made for PTL-180 (`design/handoffs/<date>-petal-steps/`): the Arrival
artboard (`design/handoffs/2026-11-02-petal-world-v0/Arrival.dc.html`, refined) and the Chime Tree in four frames (Chime1–4).
**Deviations:** arrival beat 4's tree stays pale (decided below); blurred clouds become soft gradient clouds (no blur on iPhone).

### Non-code steps
- **Try-it** on the test link with `?dev`: use the Dev rows to replay the arrival and the Chime Tree; his
  Android is fine, an iPhone too if he can borrow one.
- **Player One feels it after "release"** (`playtest`), together with PTL-180 — her link only changes on
  "release", with both tickets in it.

### Branch
`feat/ptl-195-arrival-chime-tree`, branched from `staging` after **PTL-180 merges**; squash-merged
back into `staging`.

### QA
- **Unit tests (`bun test`):**
  - **`arrivals`:** the arrival plays once per place, never for a place she has passed, and merges
    to the highest. Cleaning a damaged save never breaks it.
  - **"Oh — listen…"** is 6 words or fewer.
  - **The chimes:** 7 notes from the place's motif, every one a chord tone in key, the last on the tonic.
  - **Within limits:** the chimes stay inside the voice limit and clean themselves up; the branches open in order and the bloom is reached once.
  - **The Lavender Rain switch** happens only from the default track, and only when it's unlocked.
- **Gate:** `scripts/tk validate`, tk tests, web `bun test`, `bun run typecheck`, `bun run build`,
  engine tests.
- **Screenshots** (Chrome at 375×812 and 430×932, each opened and compared with the handoff): arrival
  frames 1–4 at dawn; frame 3 in Moonlight; the arrival with Reduce Motion; the Chime Tree in colour with Petal at its foot, the branches opening, full bloom with Petal's loop, the petals drifting down the Road; the Chime Tree with Reduce Motion. No
  console errors.
- **Listen check:** the chimes play the place's melody and resolve gently; every note in key; Lavender Rain arrives only by
  the rule above.
- **WebKit soak** (`web/scripts/soak.ts`, iPhone 15 Pro profile): the arrival and the Chime Tree replayed 10 times — the page's element count comes back to where it started, and live sounds stay bounded.
- **Playtest** (`playtest` label): Brody on the test link, then Player One after the release. "Did it
  feel like arriving somewhere new? Did the Chime Tree make you smile?"

### Vibe check
- **Girly:** a pink-arched place revealed through parting mist; Petal's soft "Oh — listen…".
- **Fun:** a tree that sings its place's song as it blooms, and Petal's little loop of joy.
- **Relaxing:** slow reveals, every sound in key and faded in; a tap always moves things along.
- **Calm risks:** the finale gets long (the Chime Tree + postcard + next name ≈ 15 s, once every few days; a tap moves it
  on); Reduce Motion: the branches cross-fade into bloom in turn, same chimes.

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
- Design source: the same Claude Design pass as PTL-180 (the Arrival artboard + the Chime Tree frames).
- Labels: `playtest`.

## Activity

- 2026-11-04 22:43 · claude · created in Backlog
- 2026-11-04 22:44 · claude · plan written
- 2026-11-04 22:44 · claude · status: Backlog → Awaiting Approval
- 2026-11-04 22:44 · brody · comment: Brody (2026-11-04): 'approve 180 and split it' — plan approved in chat with the recommended answers (split into PTL-180 the place + PTL-195 the arrival & Endless Stair, released together; a Claude Design pass first; Lavender Rain switch once only from the default track; the arrival stays pale; distant isle visible from home; Dawn Garden's impossible moment → PTL-196; the night secret stays native).
- 2026-11-04 22:44 · brody · status: Awaiting Approval → Ready for Development
- 2026-11-05 07:51 · brody · comment: Brody (2026-11-04): 'the endless stair does not look good and its a blatant ripoff of monument valley … no illusions/endless stairs like that' → chose 'The Chime Tree sings' and 'Yes, all of it'. Title, story, acceptance and plan rewritten in place: the finale is the Chime Tree (branches open one by one, each chime a note of the place's melody, Petal's loop, petals drift down the Road); no impossible-geometry illusions. Plan approval stands (his choice in chat).
