---
id: PTL-195
title: "Arriving at Petal Steps & the Chime Tree"
status: Done
priority: high
project: web
milestone: M1 First Bloom
labels: [design, motion, delight, playtest]
assignee: art-director
estimate: 3
parent: null
blocked_by: [PTL-180]
branch: feat/ptl-195-arrival-chime-tree
created: 2026-11-04
updated: 2026-11-07
---

## User story

As Player One, I want arriving at Petal Steps to feel like a moment — the Road gliding on, the mist parting, Petal's "Oh — listen…" — and its finale to end with the Chime Tree singing — a great sakura whose nine boughs open one by one, each chime ringing its note — so a new place feels magical.

## Acceptance criteria

- [x] The arrival vignette in four beats (Arrival.dc.html): the Road glides on, the mist parts, Petal's one line and the name, her stone glows — once per place, never for a place she has passed
- [x] The Chime Tree sings, Petal Steps' finale moment: its nine boughs open one by one, left to right, each of its nine chimes ringing its digit's note (in key, resolving on the tonic); Petal's loop of joy; the petals lift and drift down the Road toward Mist Lake — no impossible-geometry illusions (Brody, 2026-11-04)
- [x] Reduce Motion paths for both; it reaches her together with PTL-180 (one release)

## QA test points

- Screenshots: arrival frames 1–4 (dawn + Moonlight), the Chime Tree in colour / boughs opening / full bloom with Petal's loop / petals drifting down the Road; Reduce Motion; no console errors.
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
1. **The Road glides on** (about 2 s). A layer of sky with a ribbon of golden seed-stones runs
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
1. The camera eases in on the top tier, where the great sakura — **the Chime Tree** — stands with nine pearl
   chimes hanging from its boughs (Chime1).
2. **The boughs open one by one, left to right** (nine boughs, about 6 s; Chime2). Each unfurls its cloud of
   blossom, and its chime rings. There are nine chimes, one per digit: digit 1's, the longest, hangs at the far
   left and sounds lowest; digit 9's, the shortest, at the far right and highest. Each plays its digit's note
   from the track (the note she hears when she places that digit), on the bell voice, on the beat, re-voiced to
   the chord the way a finished row's arpeggio is (`complete()`), so the phrase rises in key — the same music
   she makes when she finishes a row, sung by the tree.
3. **Full bloom** (Chime3). The ninth chime completes the phrase, resolving on the tonic; Petal does its little loop of joy at
   the tree's foot (a puff of light motes, its rising "look!" notes, a blush).
4. **The petals lift** off the tree and drift down the Road — its golden seed-stones running on from the top
   tier to the right — into the mist toward Mist Lake (Chime4).

It takes about 9 s, and a tap moves it along. It stays cheap on an iPhone: nine one-off bough blooms
(transform/opacity on a few groups), nine chime notes with soft harmonies (roughly 5 sounding at once,
each cleaning itself up), petals on the shared FX canvas; no work every frame and no blur. With Reduce
Motion the boughs cross-fade into bloom in turn, with the same chimes, and the petals fade along the Road.

### Files / areas
- `web/src/ui/arrival.ts` (new): the four beats, the road layer (built, then removed), skipping,
  Reduce Motion.
- `web/src/ui/moments.ts` (new): each place's finale moment; `chimeTree()`.
- `web/src/ui/petalSteps.ts`: the Chime Tree's nine boughs and nine chimes (drawn by PTL-180 from `BOUGHS`), their bloom states and Petal's perch at the tree's foot.
- `web/src/petal.ts`: the `arrivals` memory (cleaning and merging, inside the existing Petal save)
  and the `listen` line.
- `web/src/audio/engine.ts`: `chimePhrase()`: nine notes on the bell voice, one per bough left to right, each its digit's note re-voiced to the chord, resolving on the tonic.
- `web/src/ui/home.ts`: when the arrival plays; Lavender Rain on arrival; the finale calling the
  Chime Tree.
- `web/src/strings.ts`: `S.petal.listen` ("Oh — listen…").
- `web/src/main.ts` and `web/src/ui/sheets.ts`: `__petal.arrival()` and `__petal.chimeTree()`, plus Dev
  replay rows. Neither touches the save.
- `web/src/styles.css`; `web/scripts/soak.ts` (arrival and the Chime Tree replayed 10 times);
  `web/test/moments.test.ts` (new); `web/test/petal.test.ts` and `web/test/audio-lifetime.test.ts`
  (extended).

### Design source
The Petal Steps boards in Blossom (PTL-180's handoff, `design/handoffs/<date>-petal-steps/`, from the canvas
https://claude.ai/artifact/MTx61uQDVSwW6GPpDdwYbP, version 9): `Arrival.dc.html` (the four frames, redrawn in
Blossom) and the Chime Tree in four frames (`Chime1`–`Chime4`). **Deviations:** the chime rods graduate in
length (the boards draw them one length). The old two — the arrival's tree in colour, and blurred clouds — are
gone: the Blossom boards already keep the arrival all pale and draw plain-shape clouds.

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
  - **The chimes:** 9 notes, one per bough in order left to right, each its digit's note re-voiced to the chord, in key for all three playable tracks and every chord, the last on the tonic.
  - **Within limits:** the chimes stay inside the voice limit and clean themselves up; the boughs open in order and the bloom is reached once.
  - **The Lavender Rain switch** happens only from the default track, and only when it's unlocked.
- **Gate:** `scripts/tk validate`, tk tests, web `bun test`, `bun run typecheck`, `bun run build`,
  engine tests.
- **Screenshots** (Chrome at 375×812 and 430×932, each opened and compared with its board — Arrival frames 1–4, Chime1–4): arrival
  frames 1–4 at dawn; frame 3 in Moonlight; the arrival with Reduce Motion; the Chime Tree in colour with Petal at its foot, the boughs opening, full bloom with Petal's loop, the petals drifting down the Road; the Chime Tree with Reduce Motion. No
  console errors.
- **Listen check:** the chimes play the place's melody and resolve gently; every note in key; Lavender Rain arrives only by
  the rule above.
- **WebKit soak** (`web/scripts/soak.ts`, iPhone 15 Pro profile): the arrival and the Chime Tree replayed 10 times — the page's element count comes back to where it started, and live sounds stay bounded.
- **Playtest** (`playtest` label): Brody on the test link, then Player One after the release. "Did it
  feel like arriving somewhere new? Did the Chime Tree make you smile?"

### Vibe check
- **Girly:** flower tiers and a sleeping sakura revealed through parting mist; Petal's soft "Oh — listen…".
- **Fun:** a tree that sings its place's song as it blooms, and Petal's little loop of joy.
- **Relaxing:** slow reveals, every sound in key and faded in; a tap always moves things along.
- **Calm risks:** the finale gets long (the Chime Tree + postcard + next name ≈ 16 s, once every few days; a tap moves it
  on); Reduce Motion: the boughs cross-fade into bloom in turn, same chimes.

### Decisions (Brody, 2026-11-04: "approve 180 and split it" — the recommended answers)
- **Lavender Rain on arrival:** switch once, only if she's still on the default track (Dawn Garden) and Lavender
  Rain is unlocked; her own choice of track always stays.
- **The arrival frame's one tree in colour:** not kept — the place stays all pale (PTL-179's beat-0 rule; the Blossom Arrival board now draws it this way), with a
  few drifting petals as the welcome; the tree wakes at its stone.
- **Already partway up Petal Steps when this ships:** the arrival plays the first time she opens the Road there,
  with the beats she has earned already in colour; already past it → no arrival (the back-filled postcard, and
  the distant isle).
- **Two lines in a row** at Dawn Garden's finale and the arrival: skip "Oh — it's singing!" when the arrival
  follows, so "Oh — listen…" is that visit's one line.
- Design source: the Petal Steps boards in Blossom, as PTL-180 (the Arrival board + Chime1–4).
- Labels: `playtest`.

### As built (folded in at review, 2026-11-07)
Built as planned. Where the build settled a detail or differs from the plan:
- **When the arrival plays.** After Dawn Garden's finale she stays on restored Dawn Garden (PTL-180's stay); the arrival plays on her next Road tap, not straight after the finale. That finale is wordless (Petal cheers) and the title stays Dawn Garden's — "Oh — listen…" is the visit's one line. It also plays partway up, back from an unsolved board, after a solved stone whose place she hadn't arrived at, and on PTL-201's rewound save (`{1, 0}`). A restart never drops her straight onto the Road of a place she hasn't arrived at: she lands on the Home Isle and the arrival waits for her tap, with its music.
- **The Chime Tree runs ~12–17 s**: one chime per beat on the music's own grid (a tempo change mid-phrase keeps them on the beat), the ninth on a downbeat as the tonic at or above digit 9's note, where the full song comes in. A tap opens the rest of the boughs and moves it along.
- **The Road's controls rest** during both moments.
- **Lavender Rain** arrives with her through the music box's own cross-fade (~1.2 s) rather than over two bars.
- **Memory:** `petal.arrivals` (0 by default, the highest on merge); seeing an arrival also counts as that place's welcome (`arrived`).
- **Where the code lives:** `web/src/moments.ts` (pure timings and rules: `ARRIVAL`, `arrivalTrack`, `chimePlan`), `web/src/boughs.ts` (the bough table, shared by the drawing and the song), `web/src/ui/arrival.ts`, `web/src/ui/moments.ts` (the Chime Tree and the tap-able `Steps`), `music.chimePhrase` in the engine, `chimeNotes` in `audio/theory.ts`. Dev · Moments (?dev) replays both without touching the save.
- world-bible §3.2/§5 and the Petal Steps handoff README updated to match.

## Activity

- 2026-11-04 22:43 · claude · created in Backlog
- 2026-11-04 22:44 · claude · plan written
- 2026-11-04 22:44 · claude · status: Backlog → Awaiting Approval
- 2026-11-04 22:44 · brody · comment: Brody (2026-11-04): 'approve 180 and split it' — plan approved in chat with the recommended answers (split into PTL-180 the place + PTL-195 the arrival & Endless Stair, released together; a Claude Design pass first; Lavender Rain switch once only from the default track; the arrival stays pale; distant isle visible from home; Dawn Garden's impossible moment → PTL-196; the night secret stays native).
- 2026-11-04 22:44 · brody · status: Awaiting Approval → Ready for Development
- 2026-11-05 07:51 · brody · comment: Brody (2026-11-04): 'the endless stair does not look good and its a blatant ripoff of monument valley … no illusions/endless stairs like that' → chose 'The Chime Tree sings' and 'Yes, all of it'. Title, story, acceptance and plan rewritten in place: the finale is the Chime Tree (branches open one by one, each chime a note of the place's melody, Petal's loop, petals drift down the Road); no impossible-geometry illusions. Plan approval stands (his choice in chat).
- 2026-11-05 22:02 · claude · status: Ready for Development → Awaiting Approval
- 2026-11-05 22:02 · claude · comment: Rewritten in place for the Blossom Isles look (Brody approved the Blossom Petal Steps boards, 2026-11-05): nine boughs and nine chimes (was seven), graduated longest/lowest at left to shortest/highest at right; the boughs open left to right and each chime rings its digit's note, re-voiced to the chord like a finished row's arpeggio, resolving on the tonic; seed-stones, top tier, Chime1–4 and Arrival boards as the design source. Back to Awaiting Approval because the chime phrase changed from 'the place's motif' to the digits' rising phrase.
- 2026-11-05 22:11 · brody · comment: Plan approved in chat (2026-11-05: 'commit, approve'), including the chime phrase: the nine chimes ring the digits' notes 1→9, left to right, re-voiced to the chord like a finished row's arpeggio, resolving on the tonic.
- 2026-11-05 22:11 · brody · status: Awaiting Approval → Ready for Development
- 2026-11-07 16:06 · claude · comment: Note from PTL-201 (approved 2026-11-07): at the big web release her Road is rewound once to Petal Steps stone 1 ({chapter: 1, step: 0}) without a Dawn Garden finale just before. The arrival must play in that case too (first Road visit to Petal Steps whose arrival she hasn't seen), not only right after the finale or when she's partway up.
- 2026-11-07 16:13 · claude · branch: none → feat/ptl-195-arrival-chime-tree
- 2026-11-07 17:35 · claude · comment: Implement pass on feat/ptl-195-arrival-chime-tree off staging 8ef563e (built by the art director in a worktree; review and checks by the orchestrator).
  Commits: 32cc5be arrivals memory + chimePhrase · b7836c9 the arrival and the Chime Tree · b6b7673 chimes read the chord past grid time; soak M; as-built docs · 4fe2a22 the full song waits for the ninth chime · 3153b53 own haptics, simpler skip · 2fb3168/993c291/cbcbba5/d6cd0d4 code-review fixes.
  Gate: web 439/439 · typecheck · build 556 KB app / 149 KB css · tk 13/13 · tracker valid · engine 92/92.
  Screenshots read (WebKit iPhone 15 Pro; Chrome 375/430): arrival frames 1–4 dawn, Moonlight, Reduce Motion; the Chime Tree in colour / boughs opening / full bloom with Petal's loop / petals down the Road, Moonlight, Reduce Motion; the real stone-9 finale ending on 'Mist Lake'; the flows (Dawn Garden finale stays wordless, arrival on her next tap; partway up; rewound {1,0}; back from a board; tap to skip). No console errors.
  Soak M (arrival + Chime Tree ×10, WebKit 7 min): DOM back to idle (2727), moment layers 0, live sounds peak 22 settle 9, memory plateaus (+12 MB vs control I).
  Listen (chimeLog): one chime per beat, digits 1→8 re-voiced to the chord, the ninth the tonic on the cadence downbeat; all in key in Dawn Garden, Lavender Rain and the music box.
  As built (to fold into the plan at review): the arrival plays on her next Road tap after Dawn Garden's finale (PTL-180's stay), the finale wordless with the title kept; the Chime Tree runs ~12–17 s (one chime per beat, the ninth on a downbeat) — tap moves it on; the Road's controls hide during both; the ninth chime is the tonic above digit 9; the Lavender Rain switch uses the music box's cross-fade (~1.2 s); 'arrivals' in Petal's memory (0 default, max on merge); world-bible §3.2/§5 and the handoff README updated.
- 2026-11-07 17:35 · claude · comment: /code-review (high) on staging...feat/ptl-195-arrival-chime-tree: 10 findings, all fixed (2fb3168, 993c291, cbcbba5). /security-review not needed: no networking, iCloud, file import or personal data.
  - [HIGH] back from an unsolved board, a queued Petal line showed during the mist and 'Oh — listen…' came after → two lines a visit. Fixed: returnToRoad() starts the arrival and the board's line is skipped; hushTips(true) drops queued bubbles. Repro before: 2 lines; after: 1.
  - [MEDIUM] the solved-stone path showed Petal Steps ~0.2 s before the mist covered it. Fixed: veiled at once until the banks part. Repro before: 14 frames visible; after: 0.
  - [MEDIUM] chimes stored fixed audio times; a tempo change mid-phrase (night falling) slid them off the beat. Fixed: grid steps resolved at ring time. New test fails before, passes after.
  - [MEDIUM] busy released only in .then() → a throw would lock the Road. Fixed: finally.
  - [LOW, dev] two quick Chime Tree replays could overlap; replays left Dev rows set; a replay switched the playing track; slow replays desynced boughs from chimes — all fixed (replays change nothing).
  - [LOW] one timing source (chimePlan drives the moment); the bough table moved to pure web/src/boughs.ts; the crossing and the arrival share one landOn() with one offset.
  Integration with PTL-201: petal.test's passed-place case is now a post-release (marked) save (d6cd0d4).
- 2026-11-07 17:35 · claude · status: Ready for Development → In Progress
- 2026-11-07 20:22 · claude · status: In Progress → QA
- 2026-11-07 20:25 · claude · comment: QA gate (Brody 'happy' on the round-6 test link; rebased onto staging 416acd5, clean): tracker valid · tk 13/13 · web 439/439 · typecheck · build 556 KB app / 149 KB css · engine 92/92. Screenshots re-read on the rebased build (WebKit iPhone 15 Pro): arrival frames 3–4 dawn, frame 4 Moonlight + Reduce Motion, the Chime Tree in full bloom; arrivals 0→1 saved; DOM back to idle after the Chime Tree. No console errors.
- 2026-11-07 20:25 · claude · status: QA → In Review
- 2026-11-07 20:26 · claude · comment: branch-review · feat/ptl-195-arrival-chime-tree @ 3d12683 · no findings
  Read: web/src (engine chimePhrase/landSong/ringChimes, theory.chimeNotes, moments.ts, petal.ts arrivals/merge, ui/arrival.ts, ui/moments.ts, home.ts welcome/returnToRoad/finale, guide/petalLife/sheets/main). Skipped as non-logic: styles.css, docs, the soak script, tests (run green in the gate).
  Vibe check: girly · fun — the arrival and the Chime Tree are pure wonder; all strings in strings.ts, every movement has a Reduce Motion cross-fade, chimes in key and faded, one Petal line per visit.
- 2026-11-07 20:26 · claude · status: In Review → Ready to Merge
- 2026-11-07 20:26 · claude · comment: Merged to staging as 7d9207c (Brody 'happy' on the round-6 test link — his try-it on a device stands in for the playtest; Player One feels it at the big web release with PTL-197, 180 and 201).
- 2026-11-07 20:26 · claude · status: Ready to Merge → Done
