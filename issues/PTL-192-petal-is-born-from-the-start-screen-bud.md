---
id: PTL-192
title: "Petal is born from the start-screen bud"
status: Done
priority: low
project: web
milestone: M1 First Bloom
labels: [design, motion, delight, playtest]
assignee: art-director
estimate: 2
parent: null
blocked_by: [PTL-176]
branch: feat/ptl-192-petal-birth
created: 2026-11-03
updated: 2026-11-03
---

## User story

As Player One, I want to see Petal being born the first time I touch the bud, so the little friend feels like it came from the world, not from a menu.

## Acceptance criteria

- [x] world-bible §2 "Origin (shown, not told)": the start screen's closed bud opens on her first "touch to bloom" and Petal flies out of it to its place (the hint button / the Isle)
- [x] Only the very first time (and on "Begin again" from the tutorial); every later launch stays as it is
- [x] Reduce Motion: Petal fades in where the bud was, then at its place
- [x] A save from before births (her phone) sees it once, on the first open after the update — Petal lands on its Isle stone and says "Hi, I'm Petal." (Brody's decision)

## QA test points

- Chrome: fresh profile → touch the bud → Petal emerges and flies; second launch unchanged; Reduce Motion fade.
- Vibe: girly · fun — a tiny birth moment

_Plan via /ticket-plan._

## Plan

### Approach
The world bible says Petal "sleeps inside the closed bud on the start screen", and her first
"touch to bloom" opens the bud so Petal can fly out. Today that doesn't really happen: the bud
opens and fades, and then the tutorial's Petal flies from its own corner out to the middle of the
screen and back. This ticket makes the birth real: a short moment (about 3 seconds), shown once.

**Before the touch (birth due only):** the bud looks as it does today, except that its gold heart is
Petal asleep: a curled-up seed of light with folded wings, two closed-eye arcs (the Sleepy pose
from the guide sheet) and a halo that breathes slowly with the bud.

**The beats** (times from her touch; all timings live in one table so we can tune them):
1. **0 s · the bud blooms**: the petals spring open and the opening chord plays, both as today.
   "touch to bloom" fades away so Petal has the stage.
2. **0.4–1.3 s · Petal unfurls**: it rises about 20 px out of the bud's heart, its wings open like
   petals (using the same springy curve as the bud), the tuft uncurls, and 3–4 motes puff out.
   One soft haptic tick on phones that support it.
3. **1.4 s · first blink and first voice**: the closed arcs turn into two plum dots and it blinks
   once. Its first voice is two soft rising notes taken from the current chord and played on the
   beat (`petalVoice('up')`, the same voice as PTL-176). It blushes because it sees her.
4. **2.2 s · it flies to its place**: the veil fades (0.9 s, as today) while Petal flies in a soft
   arc with its trail of motes (about 1 s):
   - **First launch / "Begin again"** → its spot beside the tutorial bubble. It lands and the
     first bubble pops in: "Hi, I'm Petal. What should I call you?" The tutorial then runs as it
     does now. At the home tour, the tutorial's Petal steps aside and Petal is waiting on its stone
     on the Isle, so its two places come one after the other.
   - **Tutorial already done** (Player One's phone — decided: yes, once, on her first open after the update) → it flies to its
     stone on the Isle, lands, and says "Hi, I'm Petal." That counts as the visit's one line, so
     no "You're back!" follows. After that comes the usual greeting and any waiting gifts. If it's
     23:00–05:00, the newborn stays awake for this visit (`home.keepAwake()`).

**When it happens:** a small saved flag, `born`, decides.
| Situation | Birth? | Petal flies to |
|---|---|---|
| Brand-new phone (fresh save) | yes | the tutorial |
| Tutorial done, Petal never born (a v0.2.2 save, which is hers) | once | its Isle stone |
| Born already (every later launch, including a resumed one) | no, the start screen stays exactly as today, same timings | — |
| "Begin again" (replay the tutorial) | yes | the tutorial |
| App closed mid-tutorial after the birth | no, Petal simply waits in its tutorial spot | — |

`born` is saved when Petal lands, so if the app closes mid-birth the birth plays again next time.
A backup merge keeps `born` if either copy has it.

**"Begin again"**: the replay button (today "Replay the tutorial" in How Petal works; the bible
calls this notebook page "Begin again") closes the sheet, the closed bud fades back in with Petal
asleep inside it, and her touch opens it again. From there it is the same birth, and Petal flies
into the tutorial. Both labels go through the one `guideHooks.replay` hook, so this keeps working
whatever PTL-177 names it.

**Reduce Motion**: no rising and no flight. The bud opens instantly, the sleeping seed cross-fades
into the awake Petal where the bud was, its eyes open and the voice plays. Then the veil fades, and
Petal fades out at the bud and fades in at its place. About 1.5 s in all.

**Never stuck**: if anything goes wrong (no layout yet, audio still asleep), the voice is simply
skipped. A safety timeout lands Petal and carries on exactly as today, so the birth can never
stand between her and the app.

**Performance** (the v0.2.1/v0.2.2 rules): Petal is one small element and moves by transform only.
The motes go on the shared FX canvas. The unfurl is short CSS on that one small SVG, which is
removed afterwards. Nothing animates a blur, and nothing sets a custom property every frame. No new
audio nodes are added (it uses the existing texture voice, which disposes its own nodes).

### Files / areas
- `web/src/petal.ts`: `born` added to Petal's memory (fresh/sanitize/merge; missing means not born);
  `birthPlan()` (none / tutorial / isle, the table above); the beat timings for normal and Reduce Motion
- `web/src/ui/birth.ts` (new): the birth itself. A `Firefly` cradled in the bud's heart; seed →
  unfurl → blink + voice → flight to the tutorial spot or its Isle stone; resolves on landing;
  safety timeout; saves `born`
- `web/src/index.html`: an empty cradle in the bud's heart (stays empty on every later launch)
- `web/src/styles.css`: the sleeping seed, unfurl (wings, tuft, rise), blink, caption fade;
  `body.hatching` lifts Petal and its motes above the veil and hides the Isle's Petal until it
  lands; Reduce Motion
- `web/src/main.ts`: `begin()` runs the birth when `birthPlan` says so (otherwise today's code and
  timings are unchanged); `beginAgain()` wired to the replay hook; QA hooks `__petal.beginAgain(slow?)`
  (stretches every beat ×slow so each beat can be screenshotted) and `__petal.unborn()`
- `web/src/ui/tutorial.ts`: `start({ arriving })`: its Petal, first bubble and skip button wait
  for the newborn to land; the old out-and-back flight is removed
- `web/src/ui/petalLife.ts`: `petalIntroduces()`, the Isle landing's "Hi, I'm Petal." as the
  visit's one line
- `web/src/strings.ts`: `S.petal.hi`, "Hi, I'm Petal." (already in the bible's list of Petal's words)
- `web/test/petal.test.ts`: new cases (below)

### Design source
`design/handoffs/2026-11-02-petal-world-v0/Guide.dc.html` (already approved as Petal's source in
PTL-176) + world-bible §2 "Origin (shown, not told)" + the existing start-screen bud in
`web/src/index.html`. **No new artboard is needed.** The birth is put together from states already
on the sheet: *Sleepy* (closed-eye arcs, curled up → asleep in the bud), *A tiny bow* (wings folded
forward → the wings before they unfurl), *Glance, wink, blush* (its first look),
*Flying with a trail* (the flight) and *Motion & sound* (two notes from the chord; the Reduce Motion
fade). Colours come from the shared `--ff-*` gradients, so Dawn and Moonlight both work without
extra steps.
**Deviations:** (1) the sheet has no frame of the birth itself; the beats are composed from those
states, and Brody sees them at the try-it stop. If he'd like to see it on paper first, a 4-beat
"Birth" storyboard in Claude Design (like `Arrival.dc.html`) is optional. (2) The bud's heart
shows a sleeping Petal instead of the plain gold dot, but only while a birth is due.

### Non-code steps
- Brody tries it on the preview link. His phone has an existing save, so the birth plays once on
  first open (the same thing Player One will see). To watch it again: How Petal works → Replay the
  tutorial.
- Release note to self: she sees it **once**, on the first open after the update. Brody may want
  to be next to her. (If it's missed, "Begin again" replays it, but the first time only happens once.)
- `playtest` label added (motion and sound need a feel check on a device).

### Branch
`feat/ptl-192-petal-birth`, from `staging`, squash-merged back into `staging`. PTL-177 (in progress)
also touches `main.ts`/`styles.css` but in different places, and this ticket only uses
`home.petalEl()`/`home.keepAwake()` as they are. If PTL-177 lands first, branch from the updated
`staging`.

### QA
- **Unit (`bun test`, `web/test/petal.test.ts`)**: `birthPlan` for every row of the table
  (fresh → tutorial; v0.2.2 save with the tutorial done → isle, then never again once born; born →
  none on every later and resumed launch; Begin again → tutorial even when born; closed
  mid-tutorial after the birth → none). `born` sanitize/merge: missing → false, true survives a
  merge from either side, and a v0.2.2 save loads otherwise untouched. Beat timings: the Reduce
  Motion version has no flight and finishes in ≤ 1.8 s; the full version reaches the flight in
  ≤ 2.4 s and lands in ≤ 3.4 s; the voice always comes after the eyes open.
- **Gate**: `scripts/tk validate`, tk tests, web `bun test`, `bun run typecheck`, `bun run build`,
  engine tests.
- **Screenshots (Chrome 375×812, fresh profile = site data cleared; each one Read and compared with
  Guide.dc.html)**, using `__petal.beginAgain(4)` slow motion to catch each beat:
  the closed bud with Petal asleep in its heart (Dawn + Moonlight) · mid-unfurl · eyes open + blush ·
  mid-flight with the trail over the fading veil · landed beside "Hi, I'm Petal. What should I call
  you?" · a v0.2.2-shaped save (tutorial done, `__petal.unborn()`) → lands on its Isle stone with
  "Hi, I'm Petal." · **second launch**: the bud matches a staging screenshot side by side, with no
  Petal in it and the same timing to the Isle · Begin again from How Petal works → bud → birth →
  tutorial.
- **Reduce Motion**: Playwright WebKit (iPhone 15 Pro profile, `reducedMotion: 'reduce'`, the same
  setup as `web/scripts/soak.ts`): screenshots of the fade-in at the bud and the fade-in at its place.
- **Health**: no console errors; after the birth, `audioLive()` and `document.getAnimations().length`
  are back at their pre-birth numbers.
- **Playtest**: Brody on his phone, then Player One. Good feels like a tiny
  "oh!", not a cutscene: under 3½ seconds, and the two notes sound like part of the bloom chord.

### Vibe check
- **Girly**: a flower-spirit hatching from a blossom, and it blushes the first time it sees her.
- **Fun**: the surprise is that the little gold dot in the bud was someone all along.
- **Chill · relaxing**: it happens once, takes about 3 s, uses a slow spring, and every later
  launch is exactly as today.
- **Calm risks**: (1) a cutscene standing between her and the app: kept under 3½ s, once, with a
  safety timeout; (2) sound: two soft notes in the chord after the bloom arpeggio, never louder,
  silent if sound is off; (3) Reduce Motion: fades only.

### Decisions (Brody, 2026-11-03)
- Player One (tutorial already done) sees the birth **once, on her first open after the update**; new
  installs and "Replay the tutorial" see it too.
- On a replay the bud waits for her touch, like the first time. `playtest` label.

## Activity

- 2026-11-03 20:02 · claude · created in Backlog
- 2026-11-03 22:47 · claude · plan written
- 2026-11-03 22:47 · claude · status: Backlog → Awaiting Approval
- 2026-11-03 22:47 · claude · labels: +playtest
- 2026-11-03 22:49 · brody · comment: Brody (2026-11-03): 'approve all four' — plan approved in chat.
- 2026-11-03 22:49 · brody · status: Awaiting Approval → Ready for Development
- 2026-11-03 22:57 · claude · branch: none → feat/ptl-192-petal-birth
- 2026-11-03 23:11 · claude · comment: Implemented on feat/ptl-192-petal-birth (18172bf + fixes 240d7d0). /code-review (high, once): 10 findings, all fixed (the big ones: the 'hide the gold heart' rule hid Petal's own body/eyes in the bud; the newborn flew under the fading veil on a fresh phone; a quick reopen skipped her birth). Full text: scratchpad review-PTL-192.md. Web 143/143 (5 new birth tests: the plan table, born save/merge, her v0.2.2 save intact, beat timings incl. Reduce Motion order, slow motion). Screenshots read (slow motion ×4): asleep in the bud dawn/moon, bloom, unfurl, eyes + blush, flight above the veil, landed in the tutorial; her path (tutorial done) → lands on its stone with 'Hi, I'm Petal.'; second launch bud = staging's, same 1.89 s to the Isle; replay from How Petal works; Reduce Motion in WebKit (iPhone 15 Pro) fades only. Health: no console errors, animations back below pre-birth counts. Combined with PTL-177 on the test link (M1 round 1).
- 2026-11-03 23:11 · claude · status: Ready for Development → In Progress
- 2026-11-03 23:45 · claude · status: In Progress → QA
- 2026-11-03 23:48 · claude · comment: QA gate (M1 round 2, rebased onto staging a87f2f4 = PTL-177 merged): tracker valid · tk 13/13 · web 155/155 · typecheck clean · build clean · engine 92/92. Birth re-shot on the rebased build: asleep, eyes + blush, landed in the tutorial (fresh), landed on its stone on the new Isle by day and night with 'Hi, I'm Petal.', Reduce Motion in WebKit — no console errors; animations back below pre-birth counts.
- 2026-11-03 23:48 · claude · status: QA → In Review
- 2026-11-03 23:48 · claude · comment: branch-review · feat/ptl-192-petal-birth @ 2219249 · 1 finding
  [MEDIUM] web/src/ui/birth.ts hatch() — the safety net calls finish() but never takeoff(): if anything at the take-off beat throws (target(), tutorial.start()), the start screen stays up 'open' (pointer-events:none) and the tutorial never opens — she's stuck on an opened bud, against the plan's 'never stuck'. Fix: take-off runs exactly once, guarded, and finish() makes sure it has run.
  Vibe check: girly · fun — a flower-spirit hatching from the bud and blushing at her; ~3 s, once, Reduce Motion fades only.
- 2026-11-03 23:49 · claude · status: In Review → Ready to Merge
- 2026-11-03 23:50 · claude · comment: merged to staging as c82fccb (Brody's 'happy', M1 round 2). playtest: Brody felt it on his phone via the test link (standing in); Player One sees it once at the next release.
- 2026-11-03 23:50 · claude · status: Ready to Merge → Done
