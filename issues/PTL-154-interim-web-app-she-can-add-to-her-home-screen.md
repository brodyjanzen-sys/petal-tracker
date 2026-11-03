---
id: PTL-154
title: "Interim web app she can add to her home screen"
status: Done
priority: urgent
project: web
milestone: M0 Seedling
labels: [feature, playtest, ui, audio]
assignee: ios-engineer
estimate: 8
parent: null
blocked_by: []
branch: feat/ptl-154-web-app
created: 2026-11-02
updated: 2026-11-02
---

## User story

As Player One, I want to tap a Petal icon on my home screen and play a calm, beautiful sudoku right away — with music, notes, hints, a daily bloom and my progress saved — while the full iPhone app is still being made.

## Acceptance criteria

- [ ] Installable PWA: manifest, icons (incl. apple-touch-icon), standalone display, iOS safe areas, offline via service worker, no browser chrome when launched from the home screen
- [ ] Board from the feel prototype + v0 design system: breathing slab, highlights, notes (corner + centre), auto-cleanup, optional auto-notes, undo/redo, erase, gentle mistake styles (Gentle / Teacher / Purist)
- [ ] Puzzles: a graded bank across tiers (Gentle → Expert), every puzzle uniqueness-checked; Quiet Play by tier; Today's Bloom (date-seeded, same for everyone); never repeats
- [ ] Hints: mistake-first, then nudge → technique pattern → answer, from a real logical solver (no guessing)
- [ ] Play is music: digit notes, house arpeggios, adaptive layers, bloom cadence; sound toggle; works with the ringer on, with a clear option for silent mode
- [ ] Progress persists on her phone (in-progress puzzle, petals, a simple daily garden), survives closing the app; export/import backup
- [ ] Calm Contract holds: no timer shown by default, no failure states, minimal text; Reduce Motion respected

## QA test points

- Headless/Chrome checks at 375 × 812 and 430 × 932: no console errors; place digits; complete a row (ripple + arpeggio fires); solve a puzzle end-to-end (bloom); reload mid-puzzle → resumes exactly.
- `bun test` for the JS solver/grader/generator: uniqueness, soundness (hint steps never contradict the solution), tier sanity, date-seed determinism.
- Lighthouse-style PWA checks: manifest valid, service worker registered, works offline after first load.
- Device playtest on her iPhone via Add to Home Screen (PTL-156).
- Vibe: girly · chill · relaxing · fun

## Plan

**Approach.** Grow the feel prototype into a real installable web app in `web/`: Bun + TypeScript, no framework, bundled by `bun build` into static files in `web/dist/` (any static host works). Visuals from the v0 Claude Design handoff (`design/handoffs/2026-11-02-petal-v0/`: tokens.css, the slab board, pebbles, icons, the Isle art) with the brief's contrast fixes; sound from `docs/game-design/audio.md`.

**Modules.**
- `web/src/engine/` — JS sudoku engine: grid, bitmask solver, uniqueness, seeded RNG, generator, a human-technique solver (singles → locked candidates → subsets → X-Wing/Swordfish → XY/XYZ-Wing → skyscraper/kite) for grading and hints. `bun test` incl. the soundness property. (The Swift engine, PTL-5/6, stays the native source of truth; once it lands we can regenerate the bank with it.)
- `web/scripts/gen-bank.ts` → `web/src/puzzles.json`: a graded bank per tier (Gentle, Easy, Medium, Hard, Expert); Today's Bloom = date-seeded pick, identical on every device.
- `web/src/audio/` — Web Audio synth (kalimba pluck, pad, layers, arpeggios, bloom cadence) from the prototype; `navigator.audioSession` where supported; a sound toggle + "play on silent" option.
- `web/src/ui/` — Home (Isle, three wordless choices), Board, Bloom, Garden calendar, Settings sheet.
- `web/src/store/` — versioned localStorage schema: in-progress puzzle (save every move), petals, garden days, settings, seen-puzzle ledger; export/import backup.
- `web/public/` — manifest, service worker (offline, cache-busting by build hash), icons incl. 180 px apple-touch-icon.

**iOS specifics.** Standalone meta tags, `viewport-fit=cover` + safe areas, no double-tap zoom, no overscroll bounce, audio unlocked on first tap, haptic tick via the iOS 18+ switch-input technique if it works (else none).

**Non-code steps.** Hosting is PTL-155 (Brody chooses; outward-facing, so it waits for his OK). No personal content goes into this public build.

**Branch.** `feat/ptl-154-web-app` off `staging` (committed when Brody says "commit").

**QA.** `bun test` (engine); Chrome at 375×812 and 430×932 — no console errors, place/complete-row/solve/bloom, reload resumes; offline after first load; then a device check via PTL-155.

**Vibe check.** Girly (Dawn/Moonlight, petals, flowers), chill (no timer, no failure), relaxing (breathing board, music), fun (bloom, petals, garden, daily ritual).

## Activity

- 2026-11-02 19:55 · claude · created in In Progress
- 2026-11-02 19:55 · brody · plan written
- 2026-11-02 19:55 · brody · comment: Requested directly by Brody in chat (2026-11-02): 'can you make a web app for now that she can add to her home screen?' — treated as approval to build; hosting waits for his choice (PTL-155).
- 2026-11-02 19:55 · brody · branch: none → feat/ptl-154-web-app
- 2026-11-02 20:02 · ios-engineer · comment: Scope update (Brody via coordinator, 2026-11-02): sound design is now the signature feature + an XP system. Adds: a music clock (beat/bar/chord) driving audio and the board's breathing; tracks as data (audio/tracks/*.json, spec in docs/game-design/audio.md §2) — Track 1 Dawn Garden polished (Dmaj9–Bm9–Gmaj7–A7sus4–A6, 70 bpm), Tracks 2 Lavender Rain and 3 Music Box Dreams as unlockables, the rest as locked silhouettes; the harmonizer (§3) and responsive signals (§4); Bloom levels (petals = XP, never spent; L→L+1 needs 20+6·(L−1); tracks unlock at Bloom 1/3/5/7/10/13/16/20) with a level indicator, level-up gift moment and a music-box track picker; dev-only level grant for QA. New priority order: PWA + board + bank first, then sound/tracks/XP, then hints, then home Isle/garden.
- 2026-11-02 20:03 · claude · comment: Scope addition from Brody (2026-11-02): sound is the signature — track system, harmonizer, responsive signals, Track 1 + 2 unlockables, Bloom levels (petals as XP). Spec: docs/game-design/audio.md + progression.md.
- 2026-11-02 20:28 · ios-engineer · comment: Built & verified (web/). bun test 36/36 (engine soundness across 40 hard puzzles/2,311 steps; all 300 bank puzzles re-verified unique + graded; theory/tracks; Bloom levels; store sanitize/export/two-copy merge); strict tsc clean; build → web/dist/ (804 KB, 13 files). Chrome at 375×812 + 430×932: home/Isle, daily board, place/blush/peer/same-digit, hint ladder (mistake-first → nudge → 'Only spot' → place), column ripple, full bloom (+16 petals = 8+5+3), level-up gifts (Bloom 3 Lavender Rain, 4 Sakura, 5 Music Box Dreams) + track switch, music box picker, garden, settings, resume after reload, offline relaunch with server stopped; console clean. Fixed during QA: gift box class collision; two open copies clobbering progress (now rev + merge, never loses petals/days/games). Not verified: audio by ear, haptics on device → playtest via PTL-155.
- 2026-11-02 20:29 · brody · comment: Lead check 2026-11-02: bun test 36/36, build 804 KB, no external network calls (only the SW caching its own files), Isle home + Today's Bloom board render cleanly in Moonlight, no console errors. Waiting on Brody to try it (after PTL-155 hosting).
- 2026-11-02 21:08 · claude · comment: Merged to staging as c417785 (Brody: 'commit and merge them all'). Gate after merge: web tests 36/36 ✓, build ✓. Not Done yet: playtest label — needs a device check after hosting (PTL-155).
- 2026-11-02 21:08 · claude · status: In Progress → QA
- 2026-11-02 22:55 · claude · comment: Released in web v0.2.0 (Brody: 'release', 2026-11-02): staging a4b5944 → main 5108eee, tag v0.2.0, live at https://petal-bloom-1g8.pages.dev (verified: update arrives on second open, no console errors).
- 2026-11-02 22:55 · claude · status: QA → Done
