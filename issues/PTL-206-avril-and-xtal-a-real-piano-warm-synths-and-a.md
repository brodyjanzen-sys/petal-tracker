---
id: PTL-206
title: "Avril & Xtal: a real piano, warm synths and a real space for Petal's music"
status: Todo
priority: high
project: web
milestone: null
labels: [audio, design, playtest]
assignee: sound-designer
estimate: 8
parent: null
blocked_by: [PTL-205]
branch: null
created: 2026-11-13
updated: 2026-11-13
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

_No plan yet._

## Activity

- 2026-11-13 23:09 · claude · created in Todo
