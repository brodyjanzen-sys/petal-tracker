---
id: PTL-205
title: "Her notes always harmonize: each digit a step on the chord, gently on the beat, no random pitches"
status: Canceled
priority: high
project: web
milestone: "M2 Avril & Xtal"
labels: [audio, playtest]
assignee: sound-designer
estimate: 3
parent: null
blocked_by: []
branch: milestone/web-m2-avril-and-xtal
created: 2026-11-13
updated: 2026-12-18
---

## User story

As Player One, I want every note Petal plays when I place a number to belong to the music, landing with the beat and moving in gentle lines, so that solving sounds like I'm playing a soft song rather than random tones.

## What we heard
Brody (2026-11-13): "when it plays the random tones in a line it sounds too atonal… I would love… for the sounds to actually harmonize." The causes, in `web/src/audio`:
- each digit has one fixed note (D4…A5) that plays the instant she taps, off the beat, so a run of placements leaps up and down about an octave and a half at random moments;
- only a note a semitone from the chord is moved onto it; every other note plays as-is, against whatever chord is sounding;
- some details choose their pitch at random (the Isle's bells, the wind chimes, the birds, drops and ripples use any scale tone, not the chord).

## Acceptance criteria

- [ ] **The chord ladder.** Each digit is a step on a ladder of nine notes built from the chord sounding now: its chord tones plus its gentle colour notes (a 9th or 6th from the track's key), never a note a semitone from a chord tone. Digit 1 is the lowest step and digit 9 the highest, spanning about an octave and a half, so each digit keeps its own place in every chord.
- [ ] **On the beat, never laggy.** A placement's note lands on the next 16th when that is less than about 80 ms away, and plays at once otherwise. Her tap always answers straight away, by sight and touch.
- [ ] **Smooth lines.** A leap bigger than a sixth from her previous note folds an octave toward it (keeping the ladder's range), so a run of placements sounds like a melody, not a scatter.
- [ ] **The same everywhere her digits sing:** the note-mark, a finished row/column/box arpeggio, a finished digit's shimmer, the Chime Tree, the lake's echo and the Duet all use the ladder.
- [ ] **No random pitches anywhere.** Bells and wind chimes walk the chord step by step; birds, doves, drops, ripples and the heron take tones of the chord sounding when they sing. Timing may stay natural; pitch never does.
- [ ] **Purist stays honest:** a right and a wrong digit make exactly the same sound.
- [ ] Every track (Dawn Garden, Lavender Rain, Music Box Dreams) and every place's voices still sound as designed. Nothing louder, nothing new on screen.

## QA test points

- Unit tests (`web/test/theory.test.ts` and a new `web/test/harmony.test.ts`): for every chord in every track, the ladder has nine ascending notes, none clashing with the chord, within ~19 semitones; digit order holds; the fold never leaves the ladder's range; the quantize rule (≤ 80 ms → next 16th, else now); the right/wrong-digit sound is identical.
- Listen proxies (engine logs, as for the Duet and echo): 200 random placements over every chord: 0 clashes, 0 notes off the ladder, at most one leap over a sixth per 20 notes. Every bell, chime, bird and ripple note is a chord tone of its moment.
- Brody on the test link, on his phone's speaker: place numbers quickly and slowly on Dawn Garden and Mist Lake. Does it sound like playing a song?

## Vibe check
**Relaxing · chill:** everything she hears belongs together, and nothing jars. **Fun:** solving becomes playing music. **Calm risk:** any delay would feel laggy. It's capped at about 80 ms, and sight and haptics answer at once.

## Plan

### Approach
1. **The ladder (pure, `web/src/audio/theory.ts`).** `chordLadder(chord, keyScale, low)`: the key-scale tones from `low` upward that don't clash with the chord (chord tones plus colour notes, typically 5 per octave), the first nine. Anchored at the track's first digit note (D4 on Dawn Garden), so the register stays where it is today. `digitNote(d, chord, track)` = step d−1. The tracks' `digitNotes` stay as the register anchor and the fallback when no chord is known.
2. **Smooth lines (pure).** `foldToward(m, prev, ladder)`: if `|m − prev|` > 9 semitones and the same pitch class an octave nearer is inside the ladder's range, use that. `prev` is her last placement's note (forgotten after ~4 s of rest, so a new phrase starts fresh).
3. **Gentle quantize (`engine.ts place()` and `mark()`).** `t = next 16th if it is ≤ 80 ms away, else now + 4 ms` (a constant, `PLACE_SNAP_MS`). The harmony notes under her note already follow the chord and keep their timing relative to it.
4. **Everywhere her digits sing:** `complete()`, `digitDone()` / `gateFinished()`, `chimeNotes()`, `duetNotes()` and the echo use `digitNote()` on the chord sounding at each note's own time. `fitToChord` stays only for the motif and stones (already chord-fitted).
5. **No random pitches (`soundscape.ts`, `instruments.ts` ambience, engine bells):** the bells and `windCluster` walk the chord (next step up or down from the last bell, turning at the ends); `birdPhrase`, `cooPhrase`, drops, ripples and the heron take a `chordNow()` getter from the engine and use chord tones in their registers (a bird's trill between two neighbouring chord tones). Randomness stays only in timing, velocity and pan.
6. **Listen proxies:** extend the engine's logs (`placeLog`, `ambLog`) so tests and the QA soak can assert pitch against the chord at that moment.

### Files
`web/src/audio/theory.ts`, `engine.ts`, `soundscape.ts`, `instruments.ts` (ambience pitch only); tests `web/test/theory.test.ts`, new `web/test/harmony.test.ts`; existing Duet/Chime Tree/echo tests updated to the ladder (expectations change only where the note itself changes; none weakened). `docs/game-design/audio.md` §3 (the harmonizer) updated as built. No tracks' JSON change. No visuals change.

### Branch
`milestone/web-m2-avril-and-xtal` (milestone run), built first; one commit.

### QA
- **Gate:** `scripts/tk validate`, tk tests, web `bun test`, `bun run typecheck`, `bun run build`, engine tests.
- **Unit:** the QA test points above.
- **Listen proxies:** 200 seeded placements across all three tracks and both Isles' soundscapes (Dawn Garden woken, Petal Steps' wind, Mist Lake's echo): 0 clashes; leaps folded; every ambience pitch a chord tone.
- **Rendered audio:** an offline render (OfflineAudioContext in WebKit) of 30 s of fast placement before and after, as two WAV files Brody can compare by ear (the listening page itself arrives with PTL-206).
- **WebKit soak** (variant D + a placement storm): live sounds stay bounded, with no new nodes per note.
- **Playtest** (`playtest`): Brody on the test link on his phone's speaker, then Player One after the release.

### Vibe check
**Relaxing · chill · fun:** solving becomes playing a soft song. **Calm risk:** perceived lag. It's capped at 80 ms, and sight and haptics stay instant.

### Estimate
**3.** The ladder and fold are small and pure. Most of the work is threading it through every place her digits sing, the ambience, and the tests.

### Dependencies
None. It should go first: PTL-206 (the new instruments) builds on its proxies and sounds better on top of it.

Part of the Web M2 Avril & Xtal milestone plan: tracker/plans/web-m2-avril-and-xtal.md

## Activity

- 2026-11-13 23:09 · claude · created in Todo
- 2026-11-13 23:09 · claude · plan written
- 2026-11-13 23:09 · claude · status: Todo → Awaiting Approval
- 2026-11-13 23:09 · claude · plan revised
- 2026-11-13 23:59 · claude · milestone: none → M2 Avril & Xtal
- 2026-11-14 01:05 · claude · plan revised
- 2026-11-14 01:05 · brody · status: Awaiting Approval → Ready for Development
- 2026-11-14 01:05 · brody · comment: approved in chat — milestone plan
- 2026-11-14 01:05 · claude · branch: none → milestone/web-m2-avril-and-xtal
- 2026-11-14 01:05 · claude · status: Ready for Development → In Progress
- 2026-11-14 01:31 · claude · comment: built in 15fbb4a on milestone/web-m2-avril-and-xtal — try: place ten numbers quickly then slowly on Dawn Garden; every note fits the chord and the line moves in small steps. Gate: 647 tests pass, typecheck clean, before/after render loudness equal (−16.8 dBFS RMS). Note: finished-digit shimmer now glides with each chord instead of muting; bells walk the chord. Soak not yet run (with PTL-206).
- 2026-11-14 03:24 · claude · status: In Progress → QA
- 2026-11-14 12:14 · brody · comment: Brody (try-it): happy
- 2026-11-14 12:14 · claude · status: QA → In Review
- 2026-11-14 12:28 · claude · comment: Review: 3, 8, 9 fixed (Chime Tree strictly rises — regression test fails pre-fix; one ladder per tap; shared tonesBetween). 4 dismissed (9 ms tape delay below audibility). Security: none.
- 2026-12-18 14:23 · claude · comment: Canceled by Brody 2026-12-18: the music doesn't sound good enough to ship. The code is kept as git tag archive/web-m2-avril-and-xtal; music is revisited in the native app (project sound).
- 2026-12-18 14:23 · brody · status: In Review → Canceled
