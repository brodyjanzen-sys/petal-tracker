---
id: PTL-202
title: "Arriving at Mist Lake & the Duet"
status: Done
priority: high
project: web
milestone: M1 First Bloom
labels: [design, motion, audio, delight, playtest]
assignee: art-director
estimate: 3
parent: null
blocked_by: [PTL-181, PTL-195]
branch: feat/ptl-202-mist-lake-arrival-duet
created: 2026-11-07
updated: 2026-11-12
---

## User story

As Player One, I want arriving at Mist Lake to feel like a moment — the Road gliding on, the mist parting on a hushed lake, Petal's two notes coming back from the water and its "Shh… listen." — and its finale to end with the lake singing my own notes back as a duet while lilies open in rings and the mist rolls back to show the Road.

## Acceptance criteria

- [x] **The arrival, Mist Lake's version** (PTL-195's four beats, the Mist Lake Arrival board): the Road glides on, the mist parts on the pale, hushed lake (no track switch: the hush lands), Petal chimes its two "look!" notes and the lake sings them back a beat later, Petal says "Shh… listen." and *Mist Lake* rises, her stone glows and a ripple spreads from it. Once per place, never for a place she has passed.
- [x] **The Duet**, Mist Lake's finale (the Duet1–4 boards): the lake falls still and Petal settles on a lily pad, listening; the lake sings her last notes back in three phrases, the water answering each a beat behind on the chimes; one ring of lilies opens per phrase; the last note resolves home, the hush lifts into her whole track, the mist rolls back to show the Road, and Petal does its loop of joy. No impossible-geometry illusions.
- [x] Reduce Motion paths for both; a tap moves either along; it reaches her together with PTL-181 (one release).

## QA test points

- Screenshots: arrival frames 1–4 (day + Moonlight) and Reduce Motion; the Duet frames 1–4 (Petal listening, ring 1 opening, ring 3 open in full colour with Petal's loop, the mist rolled back with the Road shown) and Reduce Motion; no console errors.
- Listen check: Petal's two notes and their echo in key; the Duet's nine notes and nine echoes in key, resolving on the tonic; the hush lifting on that downbeat.
- Vibe: girly · fun — wonder

## Plan

### Approach
**Split from PTL-181 (Brody, 2026-11-07), exactly as PTL-195 was from PTL-180.** PTL-181 builds Mist Lake itself:
the place, its nine beats, the hush, the echo, the crossing, the postcard and the Road beyond it. This ticket adds the
two moments that happen only once: **Mist Lake's own arrival**, in which Petal teaches the echo without words, and
**the Duet** at its finale. It branches after PTL-181 merges, and the two reach her **together, in one release**.

**Built on PTL-195's machinery, as built.** PTL-195's arrival (`web/src/ui/arrival.ts`, `playArrival`) and its
`welcome()` in `web/src/ui/home.ts` already play for any place that isn't home; the `arrivals` memory, `arrivalDue`
and `sawArrival` (`web/src/petal.ts`) already count by chapter; the `Steps` class (taps that move a moment along) and
the Chime Tree's pattern (`chimePlan` in `web/src/moments.ts`, `chimePhrase` in the engine, `chimeTree` in
`web/src/ui/moments.ts`) are the template for the Duet. So by the time this ticket starts, Mist Lake already gets
PTL-195's arrival as it is ("Oh — listen…", the motif's two notes, drifting petals). This ticket makes it Mist Lake's
own and replaces the plain finale PTL-181 leaves with the Duet.

#### 1. The arrival, Mist Lake's version
**When it plays** (PTL-195's rules, unchanged):
- After Petal Steps' finale she rests on the restored Petal Steps (PTL-180's stay). Her **next tap** on the stone or
  Petal plays Mist Lake's arrival instead of the crossing.
- That finale stays wordless and keeps Petal Steps' title, because Mist Lake's arrival is still to come (PTL-195's
  one-line-a-visit rule): "Shh… listen." is that visit's line and the arrival names Mist Lake.
- Partway into Mist Lake when this ships: the first time she opens the Road there, with her earned beats in colour.
  Back from a board she solved before seeing it: just before her stone blooms. Past it: never (her back-filled postcard
  and the distant isle instead).
- A restart that would land her on Mist Lake's Road before its arrival lands her on the Home Isle; the arrival waits for
  her tap (`welcomeWaiting`).

**The four beats** (about 8 s; a tap anywhere skips to the fourth):
1. **The Road glides on.** The golden seed-stones run back into soft clouds; Petal flies ahead trailing light; the
   Chime Tree's petals drift ahead (PTL-195's road layer, unchanged). The music draws back (`music.hush`).
2. **The mist parts.** Mist Lake appears, pale and still, exactly as awake as she has made it. **There's no track
   switch:** Mist Lake has no signature track (`track: null`, so `arrivalTrack` returns nothing) and her choice stays.
   Instead **the hush lands**: as the place appears under the banks (`landOn` → `soundSync`), the lake bed fades in and
   PTL-181's hush ceiling settles over two bars.
3. **Petal teaches the echo without words.**
   - It glances back and chimes its two rising "look!" notes (`music.petalVoice('up')`).
   - A beat later **the lake sings them back**: the same two notes, softer and darker, from the other side (PTL-181's
     echo, booked on the music's grid, so always in key).
   - Petal blushes, delighted, and says **"Shh… listen."** — one new line, 2 words, in `web/src/strings.ts`
     (`S.petal.hush`). *Mist Lake* rises in Fraunces italic.
   - This beat is about a second longer than at Petal Steps, to leave room for the echo.
4. **Her stone glows, and a ripple spreads from it** across the water: the promise of beat ① (ripples), as Petal
   Steps' drifting petals promise its first beat. The Road's usual controls return; she taps the stone to play.

- **Reduce Motion:** four cross-fades, nothing moves; the ripple is a soft glow; the notes and their echo are the same.
- **One line per visit** stays true (PTL-195): Petal's "Shh… listen." is the visit's line, and no other line follows.
- **Remembered:** `sawArrival` at chapter 2 (code), kept in her backup; a replay from the Dev row saves nothing.

**How it's built:** PTL-195's arrival takes a small per-place style instead of assuming Petal Steps:
- `web/src/moments.ts`: `arrivalStyle(world)` → the line (`listen` / `hush`), the fourth beat's promise (`petals` /
  `ripple`) and the beat timings (`ARRIVAL.full` / `.reduced` at Petal Steps; Mist Lake's with the third beat ~1 s
  longer). Petal Steps' arrival is unchanged.
- `web/src/ui/arrival.ts`: `ArrivalHooks` gains `promise()` (the fourth beat's petals or ripple) and the line to say.
- `web/src/petal.ts`: `PetalLine` gains `hush` (said by the arrival, never picked by `pickLine`).
- `web/src/ui/petalLife.ts`: `petalWelcomes` says the place's line; `lineVoice('hush')` is a new voice, `echo`:
  Petal's two rising notes plus their echo (`web/src/ui/guide.ts` `SayOpts.voice` gains `'echo'`).
- `web/src/audio/engine.ts`: `echoPetal()` books the echo of Petal's two notes (the same queue as PTL-181's echoes).

#### 2. The finale — the Duet
This is the world bible's Mist Lake finale (Brody, 2026-11-04: no illusions). At stone 9, after the stone blooms, the
path sings and the last colour washes back (the lily rings still closed buds, as the Chime Tree's boughs stay bare
until they sing):
1. **The lake falls still** (about 1.5 s). The camera eases in on the pool. Petal flies to a lily pad by the pavilion
   and settles, listening. Three rings of closed lily buds lie on the water round the pavilion (the pads that drifted
   in at beat 3; `LILY_RINGS` in `web/src/lilies.ts`, from PTL-181).
2. **Phrase 1.** The lake sings her first three notes on her track's lead, one a beat; a beat behind, the water answers
   on the chimes: a canon, two voices, a duet. As the phrase ends, **ring 1's lilies open** and a ripple spreads.
3. **Phrases 2 and 3** open **rings 2 and 3**. The last note is re-voiced to resolve home, on the tonic, on a downbeat.
4. **The hush lifts.** From that downbeat her whole track plays (the full song), and the mist rolls back across the lake
   to show the Road running on into the sky. Petal does its loop of joy, its "look!" notes and a blush, and says the
   shared finale line, "Oh — it's singing!" (no new words). Then the postcard, then "Cloud Library" is named, and she
   stays on the restored lake with the Road onward (PTL-181).

- **"Her notes"** are the last nine digits she placed on the ninth Mist Lake board (`recentDigits`, PTL-181, held in
  memory only, never saved). Each is that digit's note fitted to the chord it sounds on, as a finished row's arpeggio
  and the Chime Tree's chimes are. If fewer than nine are there (a reload, or a Dev replay), the rest come from her
  track's melody.
- **How long:** one note a beat on the music's own grid, so about 12–15 s depending on the track's tempo (the Chime Tree
  came out at 12–17 s the same way). A tap moves it along.
- **Cheap:** three one-off ring blooms (transform and opacity on three groups); nine lead notes and nine light echoes
  (about 5 sounding at once, each cleaning itself up, rung by the engine's tick as the Chime Tree's chimes are); ripples
  on the shared FX canvas (`FX.ripple`, PTL-181); the mist on the existing `.clear` class; the moment's own small layer
  built for it and removed after; no work every frame, no blur.
- **Reduce Motion:** no camera move; the rings cross-fade open in turn, with the same notes.

**How it's built** (the Chime Tree's pattern, as built):
- `web/src/audio/theory.ts`: `duetNotes(digitNotes, digits, chords, tonic)` — nine lead notes fitted to their chords,
  the ninth the tonic (like `chimeNotes`).
- `web/src/audio/engine.ts`: `duet(digits, voices, flavours, lead)` books the nine lead notes on the track's lead and
  nine echoes a beat behind on the chimes, each kept as a grid step (so a tempo change can't slide them off the beat),
  and lands the cadence and the full song on the last note's downbeat (PTL-195's `songDue` / `landSong`). Returns each
  note's delay. QA log: `duetLog`.
- `web/src/moments.ts`: `duetPlan(delays, { rm, slow })` — the one source of the moment's timing: the rings in order on
  their phrases' last notes, full colour once, the mist, the end (like `chimePlan`).
- `web/src/ui/moments.ts`: `duet(h: DuetHooks)`, following its plan with `Steps` (a tap opens the rest at once and moves
  on).
- `web/src/ui/home.ts`: the finale picks the place's moment from a small table (Petal Steps → the Chime Tree, Mist Lake
  → the Duet, others → the plain finale) instead of `w === 'petal-steps'`; `duetMoment()`; the rings stay buds at beat
  9's wash until the Duet opens them.

### Files / areas
- `web/src/moments.ts`: `arrivalStyle()`; `duetPlan()`.
- `web/src/ui/arrival.ts`: the per-place line and fourth-beat promise.
- `web/src/ui/moments.ts`: `duet()`.
- `web/src/ui/home.ts`: `welcome()` with the place's style; the finale's per-place moment; `duetMoment()`;
  `arrivalQA(slow, place)` and `duetQA(slow)`.
- `web/src/ui/mistLake.ts` (PTL-181's): the rings' bud and open states for the Duet; Petal's perch on the lily pad.
- `web/src/petal.ts`: `PetalLine` + `hush`. `web/src/ui/petalLife.ts`: the place's line and its `echo` voice.
  `web/src/ui/guide.ts`: `SayOpts.voice` + `'echo'`.
- `web/src/audio/theory.ts`: `duetNotes()`. `web/src/audio/engine.ts`: `echoPetal()`, `duet()`, `duetLog`.
- `web/src/strings.ts`: `S.petal.hush` ("Shh… listen."); Dev row labels (`Mist Lake`, `Duet`).
- `web/src/main.ts` and `web/src/ui/sheets.ts`: the **Dev · Moments** row gains Mist Lake's arrival and the Duet;
  `__petal.arrival(slow, place)` and `__petal.duet(slow)`. Neither touches the save.
- `web/src/styles.css`: the rings opening, the arrival's ripple, Reduce Motion.
- `web/scripts/soak.ts`: variant **M** extended — Mist Lake's arrival and the Duet replayed 10 times each, alternating,
  then idle on the restored lake.
- Tests: `web/test/moments.test.ts` and `web/test/petal.test.ts` (extended), `web/test/audio-lifetime.test.ts`
  (extended).
- `docs/game-design/world-bible.md` (§3.3 and §5 "as built" notes), `docs/devlog.md`, the Mist Lake handoff README.

### Design source
The Mist Lake boards in Blossom (PTL-181's handoff, `design/handoffs/<date>-mist-lake/`, from the canvas "Petal — Mist
Lake"): `Arrival` (the four frames, the lake's echo of Petal's notes in frame 3) and `Duet1`–`Duet4`. Expected
deviations: the rings open on the phrases' last notes (the boards are stills); the fourth beat's ripple replaces Petal
Steps' drifting petals.

### Non-code steps
- **Try-it** on the test link with `?dev`: the Dev · Moments row replays Mist Lake's arrival and the Duet. Listen on the
  phone speaker and on headphones, in each of the three tracks. His Android is fine; an iPhone too if he can borrow one.
- **Player One feels it after "release"** (`playtest`), together with PTL-181: her link only changes on "release", with
  both tickets in it.

### Branch
`feat/ptl-<n>-mist-lake-arrival-duet`, branched from `staging` after **PTL-181 merges**; squash-merged back into
`staging`. **Blocked by PTL-181 and PTL-195** (Brody, 2026-11-07).

### QA
- **Unit tests (`bun test`):**
  - **When the arrival plays:** Mist Lake's once, at chapter 2 (code) only; never once `arrivals` ≥ 2; never for a
    place she has passed; merges to the highest; a damaged save never breaks it. After Petal Steps' finale with Mist
    Lake's arrival due, Petal Steps' finale stays wordless.
  - **No track switch at Mist Lake:** `arrivalTrack` returns nothing for a `null` track, from any track she's on.
  - **The arrival's style:** Petal Steps' unchanged (`listen`, petals, ~7 s); Mist Lake's `hush`, ripple, ~8 s; Reduce
    Motion shorter and nothing moves.
  - **"Shh… listen."** is 6 words or fewer; no other new words.
  - **Petal's two notes and their echo:** the echo lands on the grid about a beat later, fitted to the chord, quieter.
  - **The Duet:** nine lead notes from her last nine digits (the melody fills any missing), each fitted to its chord, in
    key for all three tracks and every chord, the last on the tonic on a downbeat; nine echoes a beat behind; three rings
    in order, each once, on its phrase's last note; full colour once; the plan's order fixed; a tempo change mid-Duet
    keeps the notes on the beat.
  - **Within limits:** the notes stay inside the voice budget and clean themselves up; replays leave no layers behind.
- **Gate:** `scripts/tk validate`, tk tests, web `bun test`, `bun run typecheck`, `bun run build`, engine tests.
- **Screenshots** (Playwright WebKit iPhone 15 Pro; Chrome at 375×812 and 430×932; each opened and compared with its
  board): arrival frames 1–4 by day; frame 3 in Moonlight; the arrival with Reduce Motion; Duet1–4; the Duet with
  Reduce Motion; the flows (Petal Steps' finale ending wordless, the arrival on her next tap; partway in; back from a
  board; tap to skip). No console errors.
- **Listen check** (`duetLog`, the echo log, then Brody): Petal's two notes and the lake's answer in key; the Duet's
  phrases and their echoes in key, resolving gently; the hush lifting on that downbeat feels like a breath out.
- **WebKit soak** (variant M extended, iPhone 15 Pro): the page's element count comes back each time, moment layers
  return to 0, and live sounds stay bounded.
- **Playtest** (`playtest`): Brody on the test link, then Player One after the release. "Did arriving feel like
  stepping into a quiet place? Did the Duet make you smile?"

### Vibe check
- **Girly:** a lily pond opening ring by ring, Petal blushing at its own echo, its soft "Shh… listen."
- **Fun:** the lake plays a duet with her own notes; Petal discovers the echo with her.
- **Relaxing:** slow reveals, every note in key and faded in, the hush lifting like a breath out; a tap always moves
  things along.
- **Chill:** the arrival lands the hush instead of a new track; nothing loud.
- **Calm risks:**
  - **The finale gets long:** the Duet (~12–15 s), the postcard and the next name come to about 20 s, once every few
    days; a tap moves it on.
  - **Two lines in a row:** never — PTL-195's one-line-a-visit rule holds at Petal Steps' finale and the arrival.
  - **Reduce Motion:** cross-fades for both, the same notes.
  - **No spoilers:** the mockups stay off her phone; nothing of Mist Lake shows before she reaches it.

### Decisions (Brody, 2026-11-07: "approved", the recommended answers)
- **Split from PTL-181**, estimate 3, blocked by PTL-181 and PTL-195; both reach her in one release.
- **Petal's arrival line:** keep "Shh… listen." (it tells her to listen just before the lake echoes Petal; with Petal
  Steps' "Oh — listen…" it makes a soft rhyme between arrivals).
- **No track switch at Mist Lake:** the hush lands in its place (Mist Lake has no signature track).
- Design source: the Mist Lake boards (PTL-181's design pass: Arrival, Duet1–4).
- Labels: `playtest`.

## Activity

- 2026-11-07 17:54 · claude · created in Todo
- 2026-11-07 17:54 · claude · plan written
- 2026-11-07 17:54 · claude · status: Todo → Awaiting Approval
- 2026-11-07 17:54 · claude · comment: Split from PTL-181 (Brody, 2026-11-07: 'approved' — split like Petal Steps). Reaches her together with PTL-181 in one release.
- 2026-11-07 18:54 · brody · comment: Plan approved in chat (2026-11-07: 'approve 181 and 202'), including the six refresh changes listed in chat.
- 2026-11-07 18:54 · brody · status: Awaiting Approval → Ready for Development
- 2026-11-07 20:20 · claude · comment: Mist Lake look approved (Brody, 2026-11-07) — the Arrival and Duet1–4 boards on 'Petal — Mist Lake' https://claude.ai/artifact/2TSudzUoEcLukQSarrHuSp (version 3).
- 2026-11-08 23:44 · claude · branch: none → feat/ptl-202-mist-lake-arrival-duet
- 2026-11-09 01:17 · claude · comment: Implement pass (M1 round 8) on feat/ptl-202-mist-lake-arrival-duet off staging d571bf8 (PTL-181 merged). Built by the art director in a worktree; review, fixes and checks by the orchestrator.
  Commits: 50d1b7a the Duet's music + Mist Lake's arrival rules · 199d406 the arrival and the Duet on the Isle · c19eb61 docs as built, soak variant ML · a22b7d0 + 2f642cd code-review fixes.
  Built: Mist Lake's own arrival (four beats, ~8 s; the banks part top and bottom; Petal's two notes and the lake sings them back a beat later with faint rings on the pool; 'Shh… listen.'; Mist Lake in Fraunces; a gold ripple from her stone; no track switch, the hush lands instead; Reduce Motion cross-fades). The Duet (her last nine digits — the motif fills any missing — in three phrases on her track's lead, the water answering each a beat behind on glass bells; ring 1/2/3 open on each phrase's last note; the ninth on the tonic on the cadence's downbeat where the hush lifts into her full song; full colour, Petal's loop of joy, the mist rolls back, then 'Oh — it's singing!', the postcard, 'Cloud Library'). Dev · Moments: Mist Lake + Duet; __petal.arrival(slow,'mist-lake'), __petal.duet(slow), neither touches the save. Petal Steps' arrival and the Chime Tree unchanged (re-shot).
  Gate: web 561/561 (staging 525) · typecheck · build 1269 KB · tk 13/13 · tracker valid · engine 92/92.
  Screenshots read (WebKit iPhone 15 Pro): the arrival's four beats, Moonlight, Reduce Motion; Petal Steps' arrival unchanged; the Duet's rings 1–3, full colour, the mist rolled back, the tap-through; the real finale through the postcard to 'Cloud Library' with the Road onward; Petal Steps' finale wordless when Mist Lake's arrival is due; the Chime Tree replay after the refactor. No console errors.
  Soak ML (WebKit): DOM back to 2738 after every moment, moment layers 0, peak live sounds 23, memory flat ~200–208 MB. Pre-existing (PTL-195, also on variant M): +1 listener per arrival from the line bubble — not this ticket.
  As built beyond the plan: melody fill order (her notes first, oldest first); a phrase is the fewest whole bars ≥ 4 beats (1 bar in 4/4, 2 in 3/4); answers at ~⅓ of the lead (≥ 6 dB under); Arrival frame 3's drifting notes dropped (the rings and sound carry it); a brief breath of light round the lilies by day at full colour; letGoDuet() for a Dev replay tapped to its end.
- 2026-11-09 01:17 · claude · comment: /code-review (high) on staging...feat/ptl-202-mist-lake-arrival-duet: 10 findings — all fixed. /security-review not run: no networking, iCloud, file import or personal data (recentDigits is memory only, never saved).
  Fixed (with proof):
  - [HIGH] full colour, Petal's cheer and the hush lifting waited for the ninth echo (~0.6 s late) → on the plan's time. WebKit: before full − ninth note = 0.869 s (= the echo); after 0.256 s (plan: 0.25).
  - [HIGH] a lake drawn without .lring skipped the song and the mist → it still sings and lifts. WebKit, rings removed: before song 0 notes, mist and hush stay; after 18 notes, mist rolled back, hush lifted.
  - [MEDIUM] the Duet's lead notes were fitted only when booked (unsuspended chord) → re-fitted to the chord sounding as they ring, sus included (the ninth stays the booked tonic). New test fails on 2 of 3 tracks without the fix, passes with it.
  - [MEDIUM] the arrival's ripple came from the saved journey's stone, not the glowing one Petal perches over → from the perch.
  - [MEDIUM] duetQA could leave the Road busy if enterJourney threw → one shared finaleQA with everything inside try/finally (by construction; Home isn't reachable from the page to force a throw).
  - [LOW] chimeTree's copy of the plan clock → planClock; chimeQA/duetQA and chimeMoment/duetMoment near-copies → finaleQA + runMoment + finaleRunner; scattered finale string checks → FINALES table (wakeClass, ownsMist); ringDuet's orphaned doc comment; the plan's unused 'out' event now drives the camera's ease-out.
  Full findings: scratchpad ptl202-code-review.jsonl.
- 2026-11-09 01:17 · claude · status: Ready for Development → In Progress
- 2026-11-12 19:57 · claude · status: In Progress → QA
- 2026-11-12 20:03 · claude · comment: QA gate (Brody 'happy' on the round-8 test link; rebased onto staging 409f876 — only a devlog conflict, both entries kept): tracker valid · tk 13/13 · web 561/561 · typecheck · build 1269 KB (app-o1byhyc0.js, byte-identical to the build he tried) · engine 92/92. Screenshots re-read on the rebased build (WebKit iPhone 15 Pro): Mist Lake's arrival — the banks parting over the pale lake, Petal flying in; 'Mist Lake' with Petal on stone 1; the same with Reduce Motion (cross-fade); the Duet — camera in on the pool, Petal on a lily pad, ring 1 open; its end in full colour, every lily open, the mist rolled back to the Road onward; Petal Steps' arrival unchanged ('Oh — listen…'). No console errors.
- 2026-11-12 20:03 · claude · status: QA → In Review
- 2026-11-12 20:03 · claude · comment: branch-review · feat/ptl-202-mist-lake-arrival-duet @ 730dd8b · no findings
  Read: web/src (audio/engine.ts duet/ringDuet/echoPetal, audio/theory.ts duetNotes, moments.ts duetPlan/arrivalStyle/FINALES, ui/arrival.ts bankRow/promise, ui/moments.ts duet/waterRings/planClock, ui/home.ts finaleRunner/finaleQA/lakeAnswers, guide/petalLife voice plumbing, sheets Dev row). Skipped as non-logic: docs, handoff README, soak variant, tests (run green in the gate).
  Checked: the Duet's notes are cleared with a track change (duetDue with songDue); the ninth stays on the tonic as booked; recentDigits stays in memory, never saved; QA replays restore the Road in finally and let go of the Duet; Reduce Motion paths for the rings, the notes and the banks; strings in strings.ts.
  Vibe check: girly · chill · relaxing · fun — the lake sings her own notes back, every note in key and faded, a tap always moves it on.
- 2026-11-12 20:03 · claude · status: In Review → Ready to Merge
- 2026-11-12 20:04 · claude · comment: Merged to staging as e1d1e82 (Brody 'happy' on the round-8 test link). Done — Brody's try on the test link is the playtest, standing in (as for PTL-181 and PTL-195); Player One feels it after the release, together with PTL-181.
- 2026-11-12 20:04 · claude · status: Ready to Merge → Done
