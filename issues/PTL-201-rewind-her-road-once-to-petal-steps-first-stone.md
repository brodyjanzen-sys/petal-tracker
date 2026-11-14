---
id: PTL-201
title: "Rewind her Road once to Petal Steps' first stone at the big web release"
status: Ready to Merge
priority: high
project: web
milestone: M1 First Bloom
labels: [ux, infra, human, playtest]
assignee: ios-engineer
estimate: 2
parent: null
blocked_by: [PTL-180]
branch: fix/ptl-201-road-rewind
created: 2026-11-07
updated: 2026-11-13
---

## User story

As Player One, when the isles bloom, I want my journey to pick up at the first stone of Petal Steps, so that I get to wake it from pale. Everything I've earned stays mine.

## Acceptance criteria

- [x] Once only, the first time she opens the big web release:
  - if her Road is past Dawn Garden (Chapter 2 or later), it goes back to Petal Steps' first stone;
  - if she's still in Dawn Garden, nothing changes.
- [x] Everything else stays: petals and Bloom level, garden flowers and calendar, unlocked songs and colours, her name and picture, settings, and Dawn Garden's postcard. Her Home Isle stays in full colour.
- [x] Postcards for places from Petal Steps on come off, to be earned again with the real pictures. Petal's welcomes for those places come back.
- [x] A half-finished Road board isn't lost: it becomes the board for Petal Steps' first stone, with her digits kept. (If it's far harder than stone 1 and under half done, PTL-191's existing rule quietly swaps it for an easier board, as the plan says.)
- [x] It never runs twice:
  - not after a restart;
  - not when an older copy of the save merges in;
  - a new player is never touched.

  A backup from before the release, restored later, is rewound the same way.
- [x] The first time she opens the Road afterwards, Petal Steps is all pale and PTL-195's arrival plays.
- [ ] Brody backs up her save before the release (Settings → Backup → Save, on her phone).
- [ ] Must be Done before the big web release (PTL-197 + PTL-180 + PTL-195 together, Brody 2026-11-07).

## QA test points

- **Unit tests (store), each on a save shaped like v0.3.0's:**
  - (Chapter 2, stone 6) → Petal Steps stone 1, everything else identical;
  - still in Dawn Garden → unchanged;
  - Chapter 4 holding the Petal Steps and Mist Lake postcards → stone 1, those cards gone, Dawn Garden's kept;
  - run twice → same result;
  - merged with an unmarked older copy → still stone 1;
  - a new save that reaches Chapter 3 → never rewound;
  - an old backup imported → rewound;
  - a half-finished board → moved to stone 1 with her digits.
- **Screenshots** on the test link, with a save shaped like hers (Chapter 2 partway, Bloom, garden, postcard):
  - Home in full colour;
  - the Road: the arrival, then Petal Steps pale with stone 1 glowing;
  - the scrapbook still shows Dawn Garden;
  - Settings shows her Bloom unchanged.
- **Device:** after the release, on her phone, with Brody next to her.

Vibe: chill · fun. The journey goes on in a new world, and nothing is lost but the dots. Calm risk: dots going back could read as a loss. The arrival frames it as something new, and Brody is next to her when she first opens it.

## Plan

### Approach
Her v0.3.0 build already names the chapters after Dawn Garden (Petal Steps, Mist Lake…), but draws them with the Home Isle's borrowed path. She is partway up "Petal Steps" now (Brody, 2026-11-07). If nothing changes, the big release would drop her halfway into, or past, a place she has never seen wake. This ticket gives her Road one gentle, one-time step back to Petal Steps' first stone, and keeps everything else.

**One rewind, in the save's cleaner.** Every save passes through the cleaner (`sanitize`): her save as it loads, the stored copy merged in when she saves, and an imported backup. The rewind lives there, so every path gets it. Both sides of a merge are then already rewound before the "the journey only moves forward" rule compares them.

What the rewind does to a save that isn't marked yet:
- **The Road:** Chapter 2 or later (code: `journey.chapter ≥ 1`) becomes Petal Steps stone 1 (`{chapter: 1, step: 0}`). A save still in Dawn Garden is left as it is.
- **Postcards:** cards for places from Petal Steps on are removed. Dawn Garden's stays.
- **Petal's welcome** ("Shall we go on?", `petal.arrived`) drops back to Petal Steps, so his welcomes for the places she'll redo come back. Petal Steps itself gets PTL-195's arrival line instead.
- **A half-finished Road board** (an unsolved `journey:c:s` from Petal Steps on; there's at most one) is re-keyed to `journey:1:0`, with her digits kept. The resume pointers (`current`, `quietCurrent`) follow it. If it's far harder than stone 1 and under half done, PTL-191's existing rule swaps it quietly.
- **Kept as they are:**
  - petals and Bloom, days, garden flowers, unlocked songs and colours;
  - profile, settings, tutorial;
  - the easing (`adapt`);
  - `seen`, so replayed stones pick puzzles she hasn't solved where a stone has alternates.
- **Then the save is marked.**

**The mark** is a single tutorial-tip key (`tutorial.tips.roadrewind = 1`), not a new field. v0.3.0's own cleaner keeps tip keys, and its merge unions them, so an old copy left open can't wipe the mark and make the rewind run again.
- A brand-new save is born marked, so a new player is never touched.
- A backup exported before the release has no mark, so restoring it rewinds it the same way.

**The arrival follows by itself.** PTL-195 plays its arrival "the first time she opens the Road there" for a place whose arrival she hasn't seen. After the rewind she is at Petal Steps stone 1, all pale, so the arrival plays. Her Home Isle stays in full colour: Dawn Garden is finished.
- PTL-180's derived stay applies: she stands on restored Dawn Garden with the Road onward, and her stone crosses to Petal Steps.
- **Coordination with PTL-195:** its arrival must also play at Petal Steps stone 1 when no Dawn Garden finale came just before (the rewound case), not only "right after the finale" or "partway up". This note goes on PTL-195 when this plan is written.

**Out of scope:**
- any other reset (Brody: "Only her Road");
- any words about the rewind (none are needed; the arrival is the moment);
- carrying web progress to the native app (PTL-184).

### Files / areas
- `web/src/rewind.ts` (new): `rewindRoad(save)`, pure and unit-testable. It does the five steps above and returns the save marked. `ROAD_REWIND_KEY = 'roadrewind'`.
- `web/src/store.ts`:
  - `sanitize` calls `rewindRoad` after cleaning, when the raw save has no mark;
  - `fresh()` is born marked;
  - `merge` already unions tips;
  - export and import already go through `sanitize`.
- `web/src/keepsakes.ts`: a small helper to drop cards from a chapter on (the scrapbook is checked for duplicates when cards are earned again).
- `web/test/rewind.test.ts` (new); `web/test/store.test.ts` (extended).
- `docs/devlog.md`; the release checklist note.

### Non-code steps
- **Brody, before the release:**
  - On her phone, open Settings → Backup → Save and keep the file somewhere private. It holds her name and picture.
  - The file is the way back if anything ever went wrong.
- **Brody, at the release:** be next to her the first time she opens it. The Isle has bloomed, and her journey goes on at Petal Steps.
- **Playtest after the release:**
  - the arrival plays;
  - Petal Steps is pale with stone 1 glowing;
  - her garden, Bloom and songs are as she left them;
  - Dawn Garden's postcard is still in the scrapbook.

### Branch
`fix/ptl-201-road-rewind`, from `staging` after PTL-180 merges, and squash-merged back. It can be built alongside PTL-195, since the files don't overlap. It reaches her only in the big release, with PTL-197, PTL-180 and PTL-195.

### QA
- **Unit tests (`bun test`), each on a save in v0.3.0's shape:**
  - (Chapter 2, stone 6) → `{1, 0}`; petals, days, games, profile, settings, scrapbook (Dawn Garden) and tips are otherwise identical.
  - Still in Dawn Garden (`{0, 7}`) → unchanged, and marked.
  - `{3, 2}` holding the Petal Steps and Mist Lake postcards → `{1, 0}`, those two cards gone, Dawn Garden's kept, `petal.arrived` ≤ 1.
  - Running the cleaner twice gives the same result.
  - A marked save at `{1, 4}` merged with an unmarked older copy at `{1, 6}` → stays `{1, 4}` (the old copy is rewound before the compare).
  - A fresh save that walks to `{2, 0}` and is cleaned again is never rewound.
  - `importJSON` of an unmarked backup → rewound.
  - A half-finished `journey:1:5` board → `journey:1:0` with the same values, and `current` follows. A solved one is left alone.
  - The mark survives v0.3.0's cleaner and merge, tested against the old functions copied from `main`.
- **Gate:**
  - `scripts/tk validate`
  - tk tests
  - web `bun test`, `bun run typecheck`, `bun run build`
  - engine tests
- **Screenshots** (Playwright WebKit with the iPhone 15 Pro profile, plus Chrome at 375 and 430), with a seeded save in the shape of hers (Chapter 2 partway, Bloom ~12, a month of garden, Dawn Garden's postcard). I open and read each one:
  - Home in full colour, before and after;
  - the Road: PTL-195's arrival frames, then Petal Steps pale with stone 1 glowing (once PTL-195 is on the combined test link);
  - the scrapbook with Dawn Garden's card;
  - Settings showing the same Bloom;
  - no console errors.
- **Test link:** the rewind runs on Brody's own test-link save too, which is how he tries it.

### Vibe check
- **Chill:** nothing she has made is lost: her garden, her Bloom, her songs, her picture.
- **Fun:** the next thing she sees is a whole new place waking up, with its arrival.
- **Relaxing:** no words and no notice. The arrival frames it.
- **Girly:** her scrapbook and garden stay full.
- **Calm risk:** her Road dots go back, and that could read as a loss. The arrival frames it as new, and Brody is next to her for the first look.

### As built (folded in at review, 2026-11-07)
Built as planned. Where the build settled a detail:
- **The mark's value** is the time of the rewind (`tutorial.tips.roadrewind`); a brand-new save is born marked.
- **A damaged save is never rewound.** Only a save whose tutorial came in whole (or had none at all) can be rewound; one whose tips were damaged may have lost the mark, so it is only marked.
- **Resume follows the moved board:** after a restart, `resumeKey()` finds her open board at `journey:1:0`. An unsolved board already at stone 1 is never overwritten.
- **Petal's memory:** `petal.arrived` drops to at most 1 and `petal.arrivals` to 0, so PTL-195's arrival plays at Petal Steps (checked with both merged).
- `__petal.resetTutorial` (QA) keeps the mark.
- Tests: `web/test/rewind.test.ts`, against v0.3.0's own store and Petal-memory code (`web/test/fixtures/store-v030.ts`, `petal-v030.ts`); six existing tests now carry the mark or expect the rewind (none weakened).
- **Kept by design (code review):** an old v0.3.0 copy left open in a second tab could undo the rewind. On her phone the home-screen app is one page that updates in place, and Brody is with her at the first open.

## Activity

- 2026-11-07 16:04 · claude · created in Todo
- 2026-11-07 16:06 · claude · plan written
- 2026-11-07 16:06 · claude · status: Todo → Awaiting Approval
- 2026-11-07 16:06 · brody · comment: Brody (2026-11-07, chat): she's gotten quite far, so reset at the big web release. Chose: only her Road (keep everything else); she's on Petal Steps (Chapter 2) in v0.3.0; the flower look waits so PTL-197 + PTL-180 + PTL-195 + this reach her together in one big release. Plan approved in chat ('approve').
- 2026-11-07 16:06 · brody · status: Awaiting Approval → Ready for Development
- 2026-11-07 16:13 · claude · branch: none → fix/ptl-201-road-rewind
- 2026-11-07 16:34 · claude · comment: Implement pass on fix/ptl-201-road-rewind off staging 8ef563e (built by the iOS engineer in a worktree; review and checks by the orchestrator).
  Commits: 1cb068d the rewind (rewind.ts; sanitize's last step; fresh() born marked; dropFromChapter) · 675febe tests on v0.3.0-shaped saves against v0.3.0's own store (fixtures/store-v030.ts) · 6d564d0 code-review fixes.
  Gate: web 442/442 (staging 419) · typecheck · build 542 KB app · tk 13/13 · tracker valid · engine 92/92. Fail-before shown: the rewind suite against the pre-change store 8 pass / 12 fail; without the mark 12/8; each review-fix test fails with its fix undone (3 fail) and passes with it.
  Screenshots read (WebKit iPhone 15 Pro + Chrome 375/430), a v0.3.0-shaped save (Bloom 12, 31 garden days, Dawn Garden's card, half-done journey:1:5): Home in full colour with Petal Steps far off; the Road at Petal Steps all pale, stone 1 glowing; Settings Bloom 12 and all colours; a {3,2} save keeps only Dawn Garden's card; an unmarked backup restored on a new phone is rewound. No console errors. In the app: reload never rewinds again; import rewinds.
  As built beyond the plan: the mark's value is the rewind time; __petal.resetTutorial keeps the mark; tests live in web/test/rewind.test.ts (store.test.ts doesn't exist); 6 existing tests now carry the mark or expect the rewind (none weakened).
- 2026-11-07 16:34 · claude · comment: /code-review (high) on staging...fix/ptl-201-road-rewind: 10 findings — 6 fixed, 4 kept by design. /security-review not run: no networking, iCloud or file-import parsing changes, and no personal data is read or written (profile/picture untouched); the import path only gains the same sanitize step.
  Fixed:
  - [HIGH] a save whose tutorial was damaged could lose the mark and be rewound a second time → only a whole (or absent) tutorial can be rewound; restore.test's damaged-save case restored to tutorial:'x'.
  - [MEDIUM] the resume note after a restart pointed at the moved board's old key → resumeKey() finds it at journey:1:0.
  - [MEDIUM] an unsolved journey:1:0 could be overwritten by the moved board → it's kept.
  - [LOW] restore.ts's 'only moves forward' note now names the rewind; the v0.3.0 fixture's note says its helpers are live (unchanged since 1474ed9); a test name.
  Kept by design:
  - An old v0.3.0 copy left open in another tab could undo the rewind (its merge keeps the further Road). On her phone the home-screen app is one page and the update reloads it in place (v0.3.0 saves on pagehide before the new build loads and rewinds), and Brody is with her at the first open. A new storage key would fix it but adds risk to her save for a near-impossible case.
  - The moved board keeps its givens and tier; if it's far harder than stone 1 and under half done, PTL-191's startup rule swaps it for an easier board — as the approved plan says. Acceptance wording to be aligned at review.
  - petal.arrivals clamp: inert until PTL-195 keeps the field; checked on the combined test branch.
  - Tier marker/reward of a moved board: its honest tier.
- 2026-11-07 16:34 · claude · status: Ready for Development → In Progress
- 2026-11-07 20:26 · claude · status: In Progress → QA
- 2026-11-07 20:28 · claude · comment: QA gate (Brody 'happy' on the round-6 test link; rebased onto staging 7d9207c with PTL-195 merged, clean): tracker valid · tk 13/13 · web 462/462 · typecheck · build 558 KB app / 149 KB css · engine 92/92 (untouched). Screenshots re-read on the rebased build (WebKit iPhone 15 Pro), a v0.3.0-shaped save (Chapter 2 stone 6, Bloom 12, 31 garden days, Dawn Garden's card, half-done journey:1:5): rewound to {1,0} with the board moved to journey:1:0; Home in full colour; the first Road tap plays PTL-195's arrival — Petal Steps pale, stone 1 glowing, 'Oh — listen…'; Settings Bloom 12; a {3,2} save keeps only Dawn Garden's card; walk on + reload never rewinds again; an unmarked backup restored on a new phone is rewound. No console errors. The petal.arrivals clamp is now live with PTL-195 in and the arrival still plays.
- 2026-11-07 20:28 · claude · status: QA → In Review
- 2026-11-07 20:28 · claude · comment: branch-review · fix/ptl-201-road-rewind @ 50824b8 · no findings
  Read: web/src (rewind.ts, store.ts sanitize/fresh, keepsakes.dropFromChapter, main.ts resumeKey/resetTutorial, restore.ts note). Skipped as non-logic: the v0.3.0 fixtures and tests (run green in the gate).
  Order checked: backfill runs before the rewind, so backfilled cards from Petal Steps on are dropped with the rest; with PTL-195 merged, petal.arrivals is always a number and clamps to 0, so the arrival plays (seen on the rebased build).
  Vibe check: chill · fun — only the dots go back; her garden, Bloom, songs, picture and Dawn Garden's postcard stay, and the arrival makes it a beginning.
- 2026-11-07 20:29 · claude · status: In Review → Ready to Merge
- 2026-11-07 20:29 · claude · comment: Merged to staging as cba6cd2 (Brody 'happy' on the round-6 test link). Left open — code merged ≠ done. Outstanding: (1) Brody backs up her save on her phone before the release (Settings → Backup → Save, keep the file private); (2) at the release, Brody next to her for the first open; (3) playtest on her phone: the arrival plays, Petal Steps pale with stone 1 glowing, garden/Bloom/songs as she left them, Dawn Garden's postcard in the scrapbook. Then Done.
- 2026-11-13 20:03 · claude · comment: Released in web v0.4.0 (main dd39240, tag v0.4.0), published to her link 2026-11-13 after Brody confirmed her save was backed up. Live smoke test on her link (WebKit iPhone 15 Pro, a save shaped like hers: Petal Steps stone 6, unmarked): rewound to {1,0} with the mark set, petals and Dawn Garden's postcard kept; Home in full colour; the first Road tap plays Petal Steps' arrival, then Petal Steps pale with stone 1 glowing. No console errors. Outstanding: Brody's check on her phone (the arrival plays; garden, Bloom, songs, picture and Dawn Garden's postcard as she left them). Then Done.
