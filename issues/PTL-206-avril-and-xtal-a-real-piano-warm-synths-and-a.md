---
id: PTL-206
title: "Avril & Xtal: a real piano, warm synths and a real space for Petal's music"
status: Canceled
priority: high
project: web
milestone: "M2 Avril & Xtal"
labels: [audio, design, playtest]
assignee: sound-designer
estimate: 8
parent: null
blocked_by: [PTL-205]
branch: milestone/web-m2-avril-and-xtal
created: 2026-11-13
updated: 2026-12-18
---

## User story

As Player One, I want Petal's music to sound warm and real, with a soft close piano and dreamy analog-style synths in the spirit of the music I love, so that playing feels like being inside a gentle song.

## Direction
Brody (2026-11-13): the instruments "don't sound great… I would love it to sound more like aphex twin". She likes **Avril 14th** and **Xtal**. That gives the mood, never the material: we don't copy his melodies, sounds or recordings, the same rule as Monument Valley.
- **Avril 14th → the piano:** an intimate, close, soft piano, played gently and unhurried.
- **Xtal → everything around it:** warm, slightly detuned analog-style pads; a soft wordless "ahh" layer; a deep, round bass; tape warmth and drift; lots of space; and a soft, muffled break for the Rush.
- Only the calm side. Nothing harsh, glitchy or startling (the Calm Contract).

Today every voice is built from plain oscillators, and the echo is generated from noise. That's why it sounds thin and beepy on a phone.

## Acceptance criteria

- [ ] **A real piano** (recorded, free licence) is the lead on every track: soft, close and felt-like, with several velocities so gentle and firmer touches differ.
- [ ] **Warm synths, rebuilt:** pads (detuned, slowly drifting, filtered), the "ahh" layer, the bass, and the bells/celesta/music box where a better version wins on the listening page.
- [ ] **A real space:** a recorded or carefully designed room/plate echo replaces the noise one. **Tape warmth:** gentle saturation and slow drift on the music, with a whisper of hiss.
- [ ] **The Rush, Xtal-soft:** a muffled lo-fi break and a round bass replace the brushes. Never louder than today's Rush.
- [ ] **A listening page** on the test link (dev only, never in her app): each instrument old vs. candidates across its range, Dawn Garden old vs. new, and a placement run. Brody picks by ear and his picks are recorded here.
- [ ] **Mixed for her phone:** about −18 LUFS, checked on the iPhone speaker and AirPods. Every start and stop fades, and the silent switch and volume are respected.
- [ ] **Light on her iPhone:** about 6 MB of downloads at most, cached for offline. Decoded audio in memory ≤ ~25 MB. The WebKit soak stays flat (her phone used to restart from audio pile-ups, PTL-188).
- [ ] **Licences recorded** file by file in `audio/LICENSES.md` (CC0 preferred, CC-BY credited in How Petal works).

## QA test points

- Listening page screenshots, and Brody's picks recorded on the ticket.
- Offline renders (WebKit) of Dawn Garden: 60 s idle and 60 s with placements, old vs. new, as WAVs; LUFS measured by a script.
- WebKit soak D/G with the new voices: memory plateau no higher than today + 25 MB, live sounds bounded, element count flat.
- Gate: tracker, tk, web tests, typecheck, build (size reported), engine.
- Brody on the test link on his phone, then Player One after the release: "Does it feel like Avril 14th and Xtal live here?"

## Vibe check
**Girly · chill · relaxing:** a soft piano and dreamy pads, like being wrapped in a warm song. **Fun:** her own placements play the piano. **Calm risk:** samples could be louder or brighter than today's synths. Everything is normalized, LUFS-checked and faded, and the listening page lets Brody veto anything sharp.

## Plan

### Approach
Two phases, no stop between them (milestone decision, 2026-11-14): candidates and my best pick per instrument are wired in together; Brody picks by ear on the listening page at the milestone's try-it, and any swap is a fix-now (a one-line voice id change in the track JSON).

**Phase 1: source, prepare, listen**
1. **Source (licences checked file by file):**
   - **Piano:** the [Versilian Community Sample Library](https://versilian-studios.com/vcsl/) (CC0, [mirror](https://github.com/sgossner/VCSL)) uprights, plus up to two other free pianos only if their licence allows bundling in an app. Treated "felt": a soft low-pass, a slower attack and close, dry placement, with any key/pedal noise the recordings carry kept quietly.
   - **Bells, celesta, music box, kalimba:** VCSL's CC0 instruments where they exist, side by side with improved synth versions.
   - **Space:** CC0/CC-BY room or plate impulse responses, and a designed impulse rendered offline (no licence needed) as the fallback.
   - **The Rush break:** CC0 drum-machine one-shots, or synthesized, whichever is softer.
2. **Prepare (a script in `audio/tools/`, reproducible):** trim, normalize, fade the tails at ~3–4 s, mono, zones every 3 semitones from C3 to C6 with two velocity layers, encoded as AAC `.m4a` (plays on iOS and Chrome). Files go in `web/public/audio/` and are cached by the service worker, within a ~6 MB budget.
3. **Synths, rebuilt (`web/src/audio/instruments.ts`):**
   - pad: 5 detuned voices per note with a slow filter drift;
   - "ahh": a saw through two formant band-passes, gently moving;
   - bass: a round sine with soft saturation;
   - tape: one shared WaveShaper plus a slowly modulated short delay on the music bus (one long-lived node set, never per note), and a very low hiss bed.
4. **Listening page:** `?listen` (dev builds only, like `?dev`). Each instrument old vs. candidates across its range; Dawn Garden old vs. new; a placement run (with PTL-205's ladder). Plus offline-rendered WAVs to download.
5. **Picks at the try-it:** I wire in my best pick per instrument; at the milestone try-it Brody listens on his phone (speaker + AirPods) and picks. His picks are recorded on the ticket (`--as brody`); a swap is a fix-now commit before landing.

**Phase 2: wire in, mix, verify**
1. **A sampler voice** (`sampled(id)`): nearest zone, re-pitched within ±1.5 semitones, the velocity layer by velocity. Buffers decoded once and shared, and each note a Chain that disconnects itself, as today.
2. **Tracks:** each track's `instruments.lead` becomes the piano; pads and textures switch to the picks. `audio/tracks/*.json` and `audio/tracks/README.md` are updated, and the old synth voices stay as a fallback while samples load (the first notes never wait).
3. **The Rush:** the soft break and walking round bass in place of the brushes, at today's Rush loudness or below.
4. **Mix:** −18 LUFS measured on offline renders; the bus levels and the compressor tuned; checked on the iPhone speaker and AirPods.
5. **Docs:** `docs/game-design/audio.md` §5 as built, `audio/LICENSES.md`, and a credits line in How Petal works if anything is CC-BY.

### Files
`audio/tools/` (prep script), `audio/LICENSES.md`, `web/public/audio/`, `web/src/audio/instruments.ts`, `engine.ts`, `tracks.ts`, `audio/tracks/*.json`, `web/scripts/sw.template.js` / `build.ts` (cache the audio), a `?listen` page under `web/src/dev/`, tests in `web/test/` (sampler zone/velocity choice, chains disposed, fallback while loading, size budget).

### Branch
`milestone/web-m2-avril-and-xtal` (milestone run), built on top of PTL-205; one commit.

### QA
- **Gate:** tracker, tk, web `bun test`, typecheck, build (total size and audio size reported), engine.
- **Renders:** Dawn Garden old vs. new (idle and placing) as WAVs; LUFS script output.
- **WebKit soak** D/G/placement storm: memory plateau ≤ today + 25 MB, live sounds bounded, flat elements and listeners.
- **Screenshots:** the listening page (Read), and the app unchanged on screen.
- **Playtest** (`playtest`): Brody on the test link, then Player One after the release.

### Vibe check
**Girly · chill · relaxing · fun:** a soft real piano under her fingers, dreamy pads, warm tape space. **Calm risks:** loudness or brightness jumps (LUFS-checked and faded), and memory on her phone (soak-checked).

### Estimate
**8.** Sourcing and licence checks, the prep pipeline, the sampler, the rebuilt synths, the tape and space, the Rush break, the listening page, the mix and the soak.

### Dependencies
**Blocked by PTL-205** (the ladder: the piano plays her notes on it, and it touches the same engine code). The native app's PTL-161 (sampled instruments) can reuse the sets Brody picks here.

Part of the Web M2 Avril & Xtal milestone plan: tracker/plans/web-m2-avril-and-xtal.md

## Activity

- 2026-11-13 23:09 · claude · created in Todo
- 2026-11-13 23:09 · claude · plan written
- 2026-11-13 23:09 · claude · status: Todo → Awaiting Approval
- 2026-11-13 23:59 · claude · milestone: none → M2 Avril & Xtal
- 2026-11-14 01:05 · claude · plan revised
- 2026-11-14 01:05 · brody · status: Awaiting Approval → Ready for Development
- 2026-11-14 01:05 · brody · comment: approved in chat — milestone plan
- 2026-11-14 01:31 · claude · branch: none → milestone/web-m2-avril-and-xtal
- 2026-11-14 01:31 · claude · status: Ready for Development → In Progress
- 2026-11-14 03:22 · claude · comment: built in dda7727 on milestone/web-m2-avril-and-xtal — try: ?listen on the test link, flip Old/New on Dawn Garden at the Board and in the Rush, on speaker and AirPods. Gate: 697 tests, typecheck, build 3878 KB (audio 2542 KB); LUFS new vs old within ±0.8 LU, Rush quieter or level; offline soak +20 MB (≤ +25). Real-time WebKit soak can't play audio headless (clock stalls) — offline soak used instead.
- 2026-11-14 03:24 · claude · status: In Progress → QA
- 2026-11-14 12:14 · brody · comment: Brody (try-it): happy — picks kept as built (piano lead on all three tracks, chimes, analog pad + ahh)
- 2026-11-14 12:14 · claude · status: QA → In Review
- 2026-11-14 12:28 · claude · comment: Review: 1, 2, 5, 6 fixed (piano tail fades before a clashing chord; decorative notes free their slot sooner; sparkle stays on chimes; failed load stops early — all tested, new tests fail pre-fix). 7 → PTL-207 (Backlog). Security (manual): no findings.
- 2026-12-18 14:23 · claude · comment: Canceled by Brody 2026-12-18: the music doesn't sound good enough to ship. The code is kept as git tag archive/web-m2-avril-and-xtal; music is revisited in the native app (project sound).
- 2026-12-18 14:23 · brody · status: In Review → Canceled
