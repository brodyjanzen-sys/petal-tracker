---
id: PTL-175
title: "The hint firefly: a magical little guide"
status: Done
priority: high
project: web
milestone: M0 Seedling
labels: [ui, motion, audio, delight, playtest]
assignee: art-director
estimate: 3
parent: null
blocked_by: []
branch: null
created: 2026-11-02
updated: 2026-11-02
---

## User story

As Player One, I want the hint firefly to feel like a magical little friend who flies out and shows me the way, not a button.

## Acceptance criteria

- [ ] Firefly component: glowing orb + petal wings; idles in the hint button (bob, glow breathing with the music, occasional wink); stirs after ~45 s still — never auto-hints
- [ ] Tap → flies onto the board with a trail of light motes; every hop chimes through the harmonizer + light haptic
- [ ] Nudge: circles the region, light pools there; Why: hops the pattern cells drawing constellation threads (+ witness beams); Answer: hovers, ghost digit, dips in → digit blooms → flies home; "let me try" → a bow
- [ ] Gold at dawn, brighter at night; Reduce Motion → glow in place, threads fade in
- [ ] Same creature as the world's guide character (restyle-able component)

## QA test points

- Chrome screenshots: idle, mid-flight, each hint level, placement; no console errors; smooth on Android.
- Vibe: fun · girly — magic, not a menu

## Plan

_No plan yet._

## Activity

- 2026-11-02 21:45 · claude · created in In Progress
- 2026-11-02 21:45 · claude · comment: Brody (2026-11-02): 'make the hint firefly feel more magical too'. Folded into the PTL-169 builder's batch; same baseline sent to the world-bible pass so the guide character = the firefly.
- 2026-11-02 22:03 · ios-engineer · comment: Done (uncommitted): src/ui/firefly.ts — reusable guide (fireflyBody(): gold core, halo, two petal wings; styled only via --ff-core/--ff-glow/--ff-halo/--ff-wing/--ff-mote so the world-bible design can restyle it; the Journey's firefly uses the same body). Idle in the hint button: bob, halo pulsing with the music clock, occasional wink + wing flutter; stirs after 45 s still (never auto-hints). Tap: flies on a curve trailing motes on the FX canvas. Nudge: circles the house while a gold pool lights it and the rest dims. Technique: hops along pattern cells drawing gold threads; singles also get lavender witness beams. Answer: hovers, ghost digit shows; 'place it' → dips, digit blooms with sparkles, flies home; new 'let me try' leaf → tiny bow, home. Each hop/landing = a harmonized note + light haptic. Brighter halo in Moonlight. RM: no flight, threads fade in. Verified with screenshots: mid-flight (dawn), circle/pool, threads, answer + ghost, mid-dip, docked again, Moonlight witness beams; 'let me try' state checked via DOM.
- 2026-11-02 22:22 · claude · comment: Committed (Brody: 'yes') as dd3e92e on feat/ptl-169-world-modes (40/40 tests in a clean copy). On the private test link https://preview.petal-bloom-1g8.pages.dev for Brody's Android; production untouched. Next: Brody tries it → merge to staging → release.
- 2026-11-02 22:55 · claude · comment: Released in web v0.2.0 (Brody: 'release', 2026-11-02): staging a4b5944 → main 5108eee, tag v0.2.0, live at https://petal-bloom-1g8.pages.dev (verified: update arrives on second open, no console errors).
- 2026-11-02 22:55 · claude · status: In Progress → Done
