---
id: PTL-205
title: "Her notes always harmonize: each digit a step on the chord, gently on the beat, no random pitches"
status: Todo
priority: high
project: web
milestone: null
labels: [audio, playtest]
assignee: sound-designer
estimate: 3
parent: null
blocked_by: []
branch: null
created: 2026-11-13
updated: 2026-11-13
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

_No plan yet._

## Activity

- 2026-11-13 23:09 · claude · created in Todo
