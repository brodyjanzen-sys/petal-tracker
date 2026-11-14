# Web M2 Avril & Xtal: milestone plan
Status: approved by Brody 2026-11-14. Recon: `staging` dae72f2, 2026-11-14.

**What this milestone gives her.** Petal's music grows up. Every number she places plays a note that
belongs to the song: a step on a ladder built from the chord sounding now, landing gently on the beat
and moving in smooth lines instead of random leaps. Nothing in the world (bells, chimes, birds, drops,
ripples) picks a random pitch any more. Then the instruments themselves change: a soft, close, real
piano under her fingers (the mood of Avril 14th), warm drifting synth pads, a soft wordless "ahh", a
round bass, tape warmth and a real sense of space (the mood of Xtal). Mood only: no melodies, sounds or
recordings are copied. **Vibe check:** *girly* (a soft piano, dreamy pads) · *chill* (everything
belongs together, nothing jars) · *relaxing* (warm space, never louder) · *fun* (solving becomes
playing a song).

## Decisions
| Call | Decided | Rejected, and why |
|---|---|---|
| Which music work | Web M2 (PTL-205 + PTL-206): fixes what Brody heard on 2026-11-13, on her current phone | Native Sound & Music M1: no Xcode or app shell yet, so nothing she could hear before Christmas; it can reuse 206's picks later (PTL-161) |
| When Brody picks instruments | At the try-it (stop 2). I wire in my best pick per instrument; the listening page plays every candidate next to the old sound; a swap is a fix-now | A mid-build listening stop: a third stop and a slower milestone, for picks that are cheap to swap afterwards |
| Order | PTL-205 then PTL-206, one lane | Parallel lanes: both change `engine.ts` / `instruments.ts`, and 206's piano plays 205's ladder |
| Instruments as data | A pick = a voice id in `audio/tracks/*.json` (`instruments.lead` etc.), so swapping is a one-line change | Hard-coding the picks in the engine |
| Old synths | Kept as the fallback while samples load (her first notes never wait) and on the listening page as "old" | Deleting them |
| Sample source | VCSL (CC0) first; anything else only if its licence allows bundling in an app, recorded file by file | Anything with an unclear licence, any paid library (spending money is Brody's call) |

## Build order
| # | Ticket | What it builds | Blocked by | Agent | Lane |
|---|---|---|---|---|---|
| 1 | PTL-205 | The chord ladder, gentle snap to the 16th, smooth lines, no random pitches | — | sound-designer | 1 |
| 2 | PTL-206 | Real piano, rebuilt synths, tape + space, soft Rush break, listening page, mix | PTL-205 | sound-designer | 1 |

## Shared pieces
- **The ladder (PTL-205 owns it).** `chordLadder(chord, keyScale, low)` and `digitNote(d, chord, track)` in
  `web/src/audio/theory.ts`; `foldToward(m, prev, ladder)` for smooth lines. PTL-206 plays her notes through
  `digitNote()` and never re-derives pitch.
- **The listen logs (PTL-205 owns them).** `placeLog` / `ambLog` record every note with the chord of its moment;
  PTL-206's renders and soak tests read them.
- **The voice registry (PTL-206 owns it).** `voice(id)` in `instruments.ts` gains sampled voices (`sampled(id)`)
  beside the synths; tracks choose by id. The listening page enumerates the same registry.

## Tickets
### PTL-205 — Her notes always harmonize
**Approach.** As in its plan: (1) a pure ladder in `theory.ts`, nine non-clashing key-scale tones built
upward from the track's first digit note, so the register stays where it is today; (2) `foldToward`, where a
leap of more than 9 semitones from her last note folds an octave toward it inside the ladder's range,
forgotten after about 4 s of rest; (3) `place()` and `mark()` snap to the next 16th when it is no more than
80 ms away (`PLACE_SNAP_MS`), otherwise play at once; (4) `complete()`, `digitDone()`/`gateFinished()`,
`chimeNotes()`, `duetNotes()` and the echo use `digitNote()` on the chord of each note's own moment; (5) bells
and `windCluster` walk the chord; `birdPhrase`, `cooPhrase`, `rippleNote`, `heronCall` and `dropNote` take the
chord sounding now (randomness only in timing, velocity and pan); (6) listen logs.
**Design source:** `docs/game-design/audio.md` §3 (updated as built); no visual change.
**Touches:** `web/src/audio/theory.ts`, `engine.ts`, `soundscape.ts`, `instruments.ts` (ambience pitch only);
`web/test/theory.test.ts`, new `web/test/harmony.test.ts`, `web/test/audio-lifetime.test.ts` (expectations
change only where the note itself changes, none weakened); `docs/game-design/audio.md`.
**Tests & renders:** ladder per chord per track (nine ascending notes, no clash, about 19 semitones or less,
digit order holds); the fold stays in range; the snap rule; right and wrong digits sound identical; 200 seeded
placements across all three tracks and both Isles: 0 clashes, at most one leap over a sixth per 20 notes, every
ambience pitch a chord tone. Offline WebKit render of 30 s of fast placement, before and after, as WAVs.
**`playtest`:** yes. **Calm risks:** perceived lag (capped at 80 ms; sight and haptics stay instant).

### PTL-206 — Avril & Xtal: a real piano, warm synths and a real space
**Approach.** As in its plan, with phase 1's stop moved to the try-it:
1. **Source** VCSL CC0 uprights (piano), plus VCSL celesta, music box, kalimba and bells where they exist;
   CC0/CC-BY impulse responses or a designed offline impulse; a soft lo-fi break (CC0 one-shots or synthesized).
   Licences go file by file in `audio/LICENSES.md`.
2. **Prepare** with a reproducible script in `audio/tools/`: trim, normalize, fade tails at about 3–4 s, mono,
   zones every 3 semitones from C3 to C6, two velocity layers, AAC `.m4a`, into `web/public/audio/`, cached
   offline by the service worker. Budget: about 6 MB downloaded at most, decoded at about 25 MB or less.
3. **Synths, rebuilt:** pad (5 detuned voices, slow filter drift), "ahh" (saw through two moving formants), round
   bass with soft saturation, and tape (one shared saturator plus a slow wow delay on the music bus, never per
   note) with a whisper of hiss.
4. **Sampler voice:** nearest zone, re-pitched within ±1.5 semitones, velocity layer by velocity, buffers decoded
   once and shared, each note a self-disconnecting Chain; old synth while loading.
5. **Tracks:** the piano becomes the lead on all three tracks; pads and textures switch to my best picks.
6. **The Rush:** the soft break and a round walking bass replace the brushes, at today's Rush loudness or below.
7. **Listening page** `?listen` (dev builds and the test link only, never her app): each instrument old vs.
   candidates across its range, Dawn Garden old vs. new, a placement run on the ladder, and WAV downloads.
8. **Mix:** about −18 LUFS measured by a script on offline renders; bus levels and compressor tuned.
**Design source:** Brody's direction on the ticket and the memory note (Avril 14th → piano; Xtal → pads,
"ahh", bass, tape, space; calm side only).
**Touches:** `audio/tools/`, `audio/LICENSES.md`, `audio/tracks/*.json`, `audio/tracks/README.md`,
`web/public/audio/`, `web/src/audio/instruments.ts`, `engine.ts`, `tracks.ts`, `web/scripts/sw.template.js`,
`web/scripts/build.ts`, new `web/src/dev/listen.ts` (+ its entry in `main.ts` behind `?listen`), tests in
`web/test/` (zone/velocity choice, chains disposed, fallback while loading, size budget),
`docs/game-design/audio.md` §5; a credits line in How Petal works only if anything is CC-BY.
**Tests & screenshots:** the tests above; the listening page (screenshot, Read); the app's screens unchanged;
Dawn Garden renders (60 s idle and 60 s placing, old vs. new) with LUFS; WebKit soak D/G plus a placement storm:
memory plateau no more than today + 25 MB, live sounds bounded, elements and listeners flat. Build size reported.
**`playtest`:** yes. **Calm risks:** samples louder or brighter than today's synths (normalized, LUFS-checked,
faded, and Brody can veto on the listening page); memory on her iPhone (soak-checked; PTL-188 was audio pile-ups).

## How we'll know the milestone works
1. **A run of placements sounds like a melody.** On Dawn Garden, place ten numbers quickly, then ten slowly:
   every note fits the chord, the line moves in small steps, and taps still answer instantly (gate: harmony tests
   + 200-placement proxy; Brody by ear).
2. **The piano is under her fingers.** The first placement after opening a board is the soft piano (or the old
   synth for a moment while it loads, never silence); a finished row's arpeggio plays on the piano.
3. **The world is in tune.** On the Isle (Petal Steps' wind chimes, the birds, Mist Lake's ripples and echo), no
   note clashes with the chord (ambLog proxy).
4. **The Rush stays soft.** Trigger the Rush: the muffled break and round bass lift it, never louder than today
   (LUFS of a Rush render ≤ today's).
5. **Every track still sounds itself.** Switch Dawn Garden → Lavender Rain → Music Box Dreams: each keeps its feel,
   with the piano leading.
6. **Light on her phone.** Audio downloads ≤ about 6 MB and work offline after the first load; the soak stays flat.
7. **Listening page.** `?listen` on the test link plays every candidate; it is absent from her link.

## Before the build — Brody
- Nothing blocks the build. For the try-it, have **your phone and AirPods** ready: you'll pick instruments by ear on
  the listening page, on the speaker and in AirPods.

## Risks
- **VCSL's uprights may not sound "felt" enough** even after treatment. Fallback: the best other free piano whose
  licence allows bundling, or a further-treated VCSL; never a paid library without asking.
- **Download size**: a two-velocity piano across C3–C6 is the biggest item. If it busts 6 MB, zones go to every 4
  semitones before quality drops.
- **Memory on WebKit**: decoded samples are big; the soak gate catches regressions before she ever gets them.
- **Taste**: my best picks may not be Brody's; that is what the try-it and the listening page are for.
