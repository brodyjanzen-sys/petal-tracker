---
id: PTL-191
title: "Gentler: wrong numbers float away, softer puzzles, a Journey that adapts"
status: Done
priority: urgent
project: web
milestone: M0 Seedling
labels: [ux, engine, feature, playtest]
assignee: game-designer
estimate: 5
parent: null
blocked_by: []
branch: feat/ptl-191-gentler
created: 2026-11-02
updated: 2026-11-13
---

## User story

As Player One, I want puzzles that feel doable and a board that never fills up with my wrong guesses, so playing stays relaxing instead of frustrating.

## Acceptance criteria

- [x] Gentle mode (default): a wrong number blushes, wobbles, then floats away as a petal, leaving a crossed-out note of that number in the cell; never a penalty
- [x] Existing boards: wrong numbers in her in-progress games float away on first open after the update (crossed-out notes kept), with a soft line from Petal
- [x] Puzzle bank rebuilt on a per-stone curve (as built): the Journey's first stone starts at 52 givens, singles only, easing down to ~26 by the last place, with fish/wings only from stone 76; uniqueness + soundness tests still pass
- [x] Journey curve much slower, a gentle ramp across all 81 stones, + invisible adaptation that only ever eases (Brody: "it has to BE gentle, gradually increasing"): a too-hard Journey board in progress is quietly replaced, or kept and tidied if it's at least half done
- [x] ~~"Something gentler" button~~ dropped by Brody (2026-11-02: "no gentler option. it has to BE gentle, gradually increasing."); no gentler-puzzle UI anywhere
- [x] Teacher/Purist keep their behaviour; Settings copy explains Gentle ("wrong numbers float away")

## QA test points

- Unit tests: bank givens per tier; adaptive curve function; float-away keeps a crossed note and never touches givens/correct digits; tidy-on-open migration.
- Chrome: place a wrong digit → it floats away and leaves "×3"; open an old save with wrong digits → tidied; swap for gentler.
- Player One: "does it feel relaxing now?"
- Vibe: chill · relaxing — never frustrating

## Plan

_No plan yet._

## Activity

- 2026-11-02 23:42 · claude · created in In Progress
- 2026-11-02 23:42 · claude · comment: Brody (2026-11-02): 'it's to hard, it also lets the board get filled up with wrong answers which makes it impossible and frustrating'. Measured: bank Gentle 36 givens, Easy ~30, Medium+ 24–30; Journey reaches Easy at stone 4 and Medium in chapter 2.
- 2026-11-02 23:42 · claude · branch: none → feat/ptl-191-gentler
- 2026-11-02 23:42 · claude · comment: Brody (2026-11-02): 'journey should start off really easy and get harder gradually. there are a lot of levels so it can really take some time to ramp up' → per-stone curve across all 81 stones. Then: 'no gentler option. it has to BE gentle, gradually increasing.' → no 'something gentler' UI; adaptation stays invisible and only eases; too-hard in-progress Journey games are quietly replaced (kept + tidied if ≥50% done).
- 2026-11-02 23:52 · puzzle-engineer · comment: Built on feat/ptl-191-gentler: 36f2d86 (curve + generator + bank v2) and e24a45c (float-away, tidy, easing, silent replacement). Brody's scope change applied: no 'gentler' sheet; easing invisible and only ever eases; too-hard saved Journey boards (<50% done) replaced silently. Curve: place 1 52→49 givens singles-only … place 9 27→26, fish/wings only from stone 76. Bank 195 KB (tiers 60/70/70/60/40, daily 400, journey 81×4). Tests 111/111 (new: curve, journey bank uniqueness/targets, hint soundness on new bank — 110 puzzles followed to solved, easing, tidy, replacement), typecheck clean, build ok. Chrome: stone 1 = 52 givens; wrong 7 blushes then floats → crossed '7'; planted wrong digits tidied with Petal's line once; a 26-given saved Journey board silently replaced by a 52-given stone-1 puzzle; Settings caption. Reduce Motion path verified by code only.
- 2026-11-03 07:57 · claude · comment: Released in web v0.2.2 (Brody: 'release when done', 2026-11-03): main 7b91b8e, tag v0.2.2, live on her link + test link; second open verified, no console errors. Gate: tracker valid, tk 13/13, web 127/127, typecheck clean, engine ✓.
- 2026-11-03 07:57 · claude · status: In Progress → QA
- 2026-11-13 22:28 · brody · comment: Brody (2026-11-13, chat): 'all good' — the Journey feels gentle and wrong numbers float away, on her phone. Description aligned with what shipped (per-stone curve; the 'something gentler' button dropped by Brody on 2026-11-02).
- 2026-11-13 22:28 · claude · status: QA → Done
