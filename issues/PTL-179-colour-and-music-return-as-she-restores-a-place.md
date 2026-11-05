---
id: PTL-179
title: "Colour & music return as she restores a place"
status: Done
priority: high
project: web
milestone: M1 First Bloom
labels: [motion, audio, delight, playtest]
assignee: sound-designer
estimate: 3
parent: null
blocked_by: [PTL-169, PTL-177]
branch: feat/ptl-179-colour-music-return
created: 2026-11-02
updated: 2026-11-04
---

## User story

As Player One, I want each place to start pale and hushed and come back to colour and music as I solve its puzzles, so I can see and hear the magic returning.

## Acceptance criteria

- [x] A place starts at ~25% saturation with its ambience bed and a very soft pad (Brody's decision); each restore beat returns hue to one region and adds one voice to the soundscape (world-bible §3, §5)
- [x] The finale is full colour and the full signature track; restored places stay restored forever
- [x] Implemented for Dawn Garden first, data-driven for the next places
- [x] Performance: colour changes via CSS variables/filters on groups, not per-frame filters

## QA test points

- Screenshots of Dawn Garden at beats 0, 3, 6, 9 (dev switch); listen check per beat.
- Vibe: relaxing · fun — magic coming back

_Plan via /ticket-plan._

## Plan

### Approach
Each place on the Road wakes up as she plays. Dawn Garden (the Home Isle) starts **pale and
hushed**: soft pearly colours, a very soft pad, a breeze, a fountain far away. Each Journey stone she solves wakes
**one part of the Isle**. Its colour washes back in over about 2½ seconds, alongside the bit of
magic she already gets, and **one new voice joins the music**. After the ninth stone the gate opens,
the last mist lifts, the whole Isle is in full colour and the full Dawn Garden song plays. It stays
that way forever.

1. **The nine beats (Dawn Garden)**: the magic is the set she already has (PTL-169, unchanged). This
   ticket adds the colour and the voice.

   | Beat | Magic (as now) | Colour comes back to | Voice that joins |
   |---|---|---|---|
   | 0 | — | nothing yet: the whole Isle is pale (≈ 25% colour, a pearl tint, shading kept) | the hushed bed: a **very soft pad** from the start (Brody), a soft breeze, the fountain far away, a rare bird |
   | 1 | a lantern lights at the foot of the path | the blossom tree at the front + the flowers by the first stones | the pad **warms**: fuller, opening up on the chords (the glow) |
   | 2 | the stream runs again | the water: fountain basin, channel, waterfall, the little clouds beneath | **the fountain** comes close: the water bed opens, droplets on scale notes |
   | 3 | the flower terrace returns | the meadow flowers across the lawn | **kalimba**: a slow arpeggio, one note a beat |
   | 4 | the old tree blossoms | the old tree, the little mint tree and the lawn | **soft bass** on the chord roots |
   | 5 | bunting from the tower | the bell tower: walls, dome, windows, pennant | **glass bells**: a chord-tone chime now and then |
   | 6 | a little bridge over the stream | the stairs and the stepping pebbles | **piano**: two soft chord tones answering each chord change |
   | 7 | lights along the edge | the Isle's rims and cliffs | **the melody**: the track's motif returns (world-bible ⑦, "the bell rings the motif") |
   | 8 | the birds come home | the high terrace and the lilac tree | **finches** sing back, tuned to the scale |
   | 9 | the gate opens | the arch and its golden pennant, and the last mist lifts → **full colour** | **the full track**: every layer together, the kalimba flowing in 8ths |

2. **Colour, done the light way** (following the iPhone rules from v0.2.1/v0.2.2):
   - Each piece of the Isle's scenery is tagged with the beat that wakes it (`data-rg="1…9"` in
     `isleArt.ts`). The drawing and its paint order don't change.
   - "Pale" means the Isle's own colour tokens (`--mint`, `--peach`, `--lilac`, …) are swapped for
     pale twins on the shapes that are still asleep. The twins are computed from the current theme
     (`oklch(from var(--mint) l calc(c * .25) h)` with a little pearl, and a `color-mix` fallback).
     So pale works in all five themes and at night (Moonlight) without extra work.
   - The Isle carries nine "awake" classes (`w1…w9`), and they are set **once per beat**. There are
     no per-frame custom properties, no CSS or SVG filters on the Isle, no new blur and no new SVG
     filters. Once a beat has switched, it costs nothing more.
   - **The wash**: while a beat wakes, only the shapes that are waking get a 2.4 s colour cross-fade.
     That is a one-off transition on a handful of shapes, similar to the magic's existing fade, and
     the class comes off afterwards. With Reduce Motion it is a 1.2 s cross-fade (colour only,
     nothing moves).
   - **These always stay in colour**: the places she taps (the Sunlit Spot, Teahouse, Garden, music
     box, Heart Bloom and notebook from PTL-177), the stepping stones and Petal. Only the scenery
     sleeps.
   - The pearly mist veil (PTL-169) stays. It may thin a little now that the pale colours carry the
     sleepy look; we tune that at the try-it stop.
3. **Music, always in key**:
   - Each voice is a *role* ("pad", "bass", "bells", "piano"…), not fixed notes. Whatever track is
     on plays it, in that track's current chord and on its beat (the harmonizer). If she has picked
     Lavender Rain in the music box, Dawn Garden wakes in Lavender Rain's instruments and is still
     in key. Her choice of track always wins.
   - A new voice comes in on the next bar and fades in over about 2 bars, never all at once. It
     follows the existing restore shimmer.
   - Under the hood, voices are the engine's existing layers and the existing ambience bed, turned
     up and down with slow fades. That means **no new long-lived audio nodes**. The few new notes
     (piano answers, bells) use the light one-oscillator voices and stay inside the 48-voice budget
     (PTL-188).
   - The music voices apply on the Isle (home and the Road). **The board's music is unchanged**: it
     is still built by her playing (fill %). The ambience follows the place everywhere, so a
     fountain she has woken keeps running while she plays.
   - Loudness: at beat 9 home sounds as loud as it does today (a small trim under the existing
     compressor and limiter). Beat 0 is quieter but never silent.
4. **The finale (stone 9)**: the arch washes in and the last mist lifts (both as now). The music
   resolves to the home chord on the next downbeat, with the motif on bells (as now). From that bar
   the full track plays on the Isle. Then the next place's name appears, as it does today.
5. **Restored forever, with no new saved data**: how far a place is restored comes straight from her
   Journey progress, via `restoredBeats(place, journey)`: a place she has passed = 9, the place
   she's in = the stones she has solved there, a place ahead = 0. Her saved Journey only ever moves
   forward: the store's sanitize and two-copy merge keep the furthest, and replaying the tutorial
   never touches it. So a long break, an update or a second copy syncing can never make colour fade
   back. The one exception is deliberately restoring an older backup file from the Keepsake box:
   that replaces the whole save with the file, petals and Journey included, as it already does
   today. A test pins this down.
6. **Ready for the next places**: the nine beats (name + voice) live in
   `audio/places/dawn-garden.json`. That is shared data like the tracks, so the native app can read
   the same file at Christmas. Petal Steps and Mist Lake (PTL-180) add their own file plus tagged
   art. The same voices work in a different order there, and Mist Lake can add its echo voice at
   that point. Until PTL-180, later chapters keep Dawn Garden fully awake on the Isle (as today).
7. **Dev and QA tools**: `__petal.worldBeat(n)` previews beat *n*'s look and sound without touching
   the saved game. With `?dev`, Settings gets a **Dev · Isle 0–9** row so Brody can hear each step
   on his phone. She never sees this row.

**What changes for her when it ships** depends on where she is on the Road:
- **Partway through Dawn Garden**: her Isle becomes paler and quieter than it is today, matching
  what she has restored so far, and then grows back as she plays.
- **Past Dawn Garden**: the Isle is in full colour with the full song, which is richer than today.
  She first sees a place go from pale to colour at Petal Steps (PTL-180).

### Files / areas
- `audio/places/dawn-garden.json` (new): the place's chapter and signature track, and its nine beats (name + voice)
- `web/src/restore.ts` (new, UI-free): loads the place data; `restoredBeats(place, journey)`, `voicesAt(place, n)`
- `web/src/audio/soundscape.ts` (new, pure): which engine layers and ambience levels a set of voices turns on (testable without audio)
- `web/src/audio/engine.ts`: `setWorld(voices)` replaces `setWorld(n)`; the Isle's layers come from the soundscape; piano answers and bells are scheduled on the grid; ambience levels change only when the beat changes
- `web/src/audio/instruments.ts`: the ambience handle gains `set({ bed, birds })` (slow fades on the existing bed plus the bird timing, no new nodes)
- `web/src/ui/isleArt.ts`: each scenery shape tagged with its beat (drawing unchanged)
- `web/src/ui/world.ts`: `applyWorld` sets the nine awake classes; `wake(svg, beat)` runs the wash; BEATS (where the mist clears) paired with the place data
- `web/src/ui/home.ts`: `arrive()` runs the colour wash and the new voice at each beat, then the full-colour finale; `refresh()` passes the current voices to the music
- `web/src/styles.css`: pale twins of the Isle's colour tokens, the swap rule for sleeping shapes, the wash, Reduce Motion
- `web/src/main.ts`: QA hook `__petal.worldBeat(n)`
- `web/src/ui/sheets.ts`: the Dev · Isle row (`?dev` only)
- `web/scripts/soak.ts`: an arrivals-loop variant (the nine beats replayed)
- `web/test/restore.test.ts` (new), `web/test/audio-lifetime.test.ts` (extended)
- `docs/game-design/audio.md` (a "voices return" row in §4 and the voice list), `docs/devlog.md`

### Design source
`design/handoffs/2026-11-02-petal-world-v0/Arrival.dc.html` is the colour reference. Beat 2 shows
the pale place (lavender-grey, shading kept) and beat 4 shows one tree back in colour with the rest
still pale. `Main.dc.html` shows restored and pale isles side by side. **Approving this plan
approves the Arrival artboard (beats 2 and 4) as the source for pale vs colour.** Colours come only
from the existing theme tokens in `styles.css` plus their computed pale twins. No new hex colours
appear in feature code.

**Deviations:**
1. The artboard hand-picks its greys. We compute pale from the theme so it works in every theme and
   at night.
2. The sky keeps the theme's colours, where the artboard paints a pale sky. The sky is the whole
   app's background and the board shares it; the mist veil gives the pale air instead.
3. The nine pieces of magic stay PTL-169's set. She may already have seen some, and redrawing them
   is new art. The world bible's Dawn Garden list (fountain, paths, lilac tree, pennants, lamps,
   bees, bell, channel, gate) is honoured in the colour regions and voices where it fits: water at
   ②, the motif at ⑦.
4. The places she taps never go pale.

### Non-code steps
- Brody tries it on the test link with `?dev`. In Settings → Dev · Isle, step through 0 → 9 and
  listen for about 20 seconds at each step, on the phone speaker and on headphones. Then solve a
  real stone and watch one wash. His Android is fine; Safari on an iPhone too if he can borrow one.
- Player One feels it after release. Add the **`playtest`** label to the ticket. Her link is updated
  only when Brody says "release".
- Devlog entry.

### Branch
`feat/ptl-179-colour-music-return`, branched from `staging` **after PTL-177 is merged** (both
tickets change `world.ts` and `home.ts`, so add PTL-177 as a blocker). Squash-merged back into
`staging`. Estimate: 3.

### QA
- **Unit tests (`bun test`)**:
  - Dawn Garden's place file has 9 beats. Every voice comes from the voice list, none repeats, and
    the last one is `full`.
  - `restoredBeats` gives (0,0)→0, (0,3)→3, (0,8)→8, (1,0)→9, and 9 for any later chapter. Petal
    Steps stays at 0 until chapter 1.
  - **Forever**: walking all 81 stones never lowers any place's count. Merging two copies of her save
    (older into newer, and the other way round) never lowers it either, and neither does sanitizing
    a damaged save.
  - **Art tags**: every scenery shape on the main Isle in `ISLE_SVG` has a beat from 1 to 9, every
    beat has shapes, and every colour token those shapes use has a pale twin in `styles.css`. This
    catches any shape that would stay bright by accident.
  - **Soundscape**: at beat 0 the Isle has only the very soft pad, the bed is hushed and birds are rare.
    Each beat adds exactly the one voice it names. Beat 9 turns everything on. The board's layers
    don't change with the world (fill only, as today).
  - **In key**: for all three playable tracks and every chord, the piano answers and bells are chord
    tones, and the bird calls are scale tones.
  - **Clean-up**: stepping through beats 0→9→0 ten times creates no long-lived audio nodes, only
    fades. The new notes use light voices and clean themselves up.
- **Gate**: `scripts/tk validate`, tk tests, web `bun test`, `bun run typecheck`, `bun run build`,
  engine tests.
- **Screenshots** (Chrome at 375×812 and 430×932; each one Read and compared with Arrival beats 2
  and 4):
  - Dawn Garden at beats **0, 3, 6, 9** via `__petal.worldBeat(n)`
  - Moonlight at beats 0 and 9
  - the Road view at beat 3
  - one frame mid-wash during `__petal.arrive(0, 4)`
  - an arrival with Reduce Motion on
  - **WebKit** (Playwright) at beats 0 and 9, to prove the pale colours render in Safari's engine
  - no console errors
- **Listen check, per beat 0–9**: Claude checks first with the audio counters, then Brody listens.
  - Each step brings in one new voice on the next bar, fading in.
  - Nothing is out of key.
  - Beat 0 is quiet but alive; beat 9 is the full song at today's home loudness.
  - `__petal.audioLive()` stays bounded (under about 30 live sounds) while the Isle idles at beat 9.
- **WebKit soak** (`web/scripts/soak.ts`, iPhone 15 Pro profile), side by side with v0.2.2. Run
  variant D (the Isle idling at beat 9, its richest sound) and the new arrivals loop. CPU and memory
  growth must be no worse than v0.2.2, and live sounds must stay bounded.
- **Playtest**: Brody on the test link, then Player One: "does it feel like the magic is coming
  back?"

### Vibe check
- **Girly**: pearl-pale blooming back into blush, mint and lilac, with bells and finches.
- **Chill**: the Isle starts hushed (just a very soft pad), and her track choice is respected.
- **Relaxing**: every change fades in over bars; nothing sudden, nothing loud.
- **Fun**: every stone visibly and audibly gives something back. She builds the song.
- **Calm risks**:
  - Pale must read as dreamy and asleep, never sad or grey: pearl tint, shading kept, the places she
    taps stay warm.
  - A hushed Isle could feel empty: a very soft pad plays from the start, the bed never goes silent,
    and the first new voice arrives after her very first stone.
  - No guilt: colour never fades back, and there are no "restore me" prompts or badges.
  - No startle: home at beat 9 is no louder than today, and every voice fades in.

**Follow-ups (new tickets):** redraw Dawn Garden's magic to the world bible's list (fountain,
pennants, bees, the bell); friends return to the Home Isle (a finch on the Teahouse roof); haptics
for each beat (native, Christmas).

### Decisions (Brody, 2026-11-03)
- A **very soft pad plays from the start** (beat 0), so the hushed Isle is never tuneless; beat 1 warms it.
- The nine bits of magic she already has stay (redrawing to the world bible's list is a follow-up).
- Blocked by PTL-177; `playtest` label.

## Activity

- 2026-11-02 21:48 · game-designer · created in Backlog
- 2026-11-02 21:48 · game-designer · blocked_by: +PTL-169
- 2026-11-02 21:48 · game-designer · comment: From the world bible (docs/game-design/world-bible.md), written after Brody: 'i really want this to feel like a journey, a magical world.'
- 2026-11-03 22:47 · claude · plan written
- 2026-11-03 22:47 · claude · status: Backlog → Awaiting Approval
- 2026-11-03 22:47 · claude · labels: +playtest
- 2026-11-03 22:47 · claude · blocked_by: +PTL-177
- 2026-11-03 22:49 · brody · comment: Brody (2026-11-03): 'approve all four' — plan approved in chat.
- 2026-11-03 22:49 · brody · status: Awaiting Approval → Ready for Development
- 2026-11-03 23:51 · claude · branch: none → feat/ptl-179-colour-music-return
- 2026-11-03 23:51 · claude · comment: M1 round 2: build started (worktree builder, branch feat/ptl-179-colour-music-return off staging c82fccb).
- 2026-11-04 11:51 · claude · comment: Implemented on feat/ptl-179-colour-music-return (eff612b…21aa654): Dawn Garden starts pale + hushed (a very soft pad); each stone washes one region back to colour (2.4 s) and adds one voice on the next bar (pad warms → fountain → kalimba → bass → bells → piano → melody → finches → full song); beats data in audio/places/dawn-garden.json; nothing new saved (from Journey progress). Web 194/194 (39 new). Loudness beat 0 −36.8 → beat 9 −20.0 dBFS (today's home −19.5). WebKit soak: idle restored Isle 11%/25% vs staging 15%/38%; arrivals loop within noise (+4 pts WebContent, richer music). Deviations: mist veil thinner (.78→.62 home, 1→.75 Road) for readable colour; bass joins softly; a latent finale-mist specificity bug fixed; bird calls always scale tones; ambience detail waits while the audio clock is stopped; isleBase() made pure + tested. /code-review running.
- 2026-11-04 11:57 · claude · comment: /code-review (high, once): 10 findings (1 HIGH: the end-of-puzzle tail overrode the Isle's soundscape on a quick return — woken voices held back, un-woken bass/arp faded out). All being fixed on the branch now; full text in scratchpad review-PTL-179.md.
- 2026-11-04 12:25 · claude · comment: Code-review fixes (29cfd99): all 10 fixed — at home the Isle's soundscape always wins over a solved board's tail (only the pad swells); the cadence picks the first unbooked downbeat (freeBarStep, shared cadenceToTonic); brushes follow the bass level; finale sets the full world first; an arrival owns colour + voices (a refresh mid-arrival changes nothing); malformed place files keep all 9 slots; one wall-time stall check (ClockWatch) shared by engine + ambience; one owner of the pad gain; derived on(l); shared clampInt. Web 203/203; 6 new tests fail against the pre-fix code for the intended reasons. Loudness unchanged within ±0.4 dB (beat 0 −36.7 … beat 9 −20.2 dBFS). Screens identical. Playtest note: solve a stone, come straight back — the place's voices keep playing, nothing fades out.
- 2026-11-04 12:25 · claude · status: Ready for Development → In Progress
- 2026-11-04 21:51 · claude · comment: M1 round 2: on the private test link with PTL-178/179/183/189 combined (throwaway try branch; 339/339 web tests ×6 runs after fixing a cross-file test leak — fade.test.ts left engine ambience running, fixed on PTL-189 f6e09ec; PTL-189's update check 31/31 on the combined build). https://preview.petal-bloom-1g8.pages.dev — her link unchanged (v0.2.2). Waiting for Brody's try-it.
- 2026-11-04 22:54 · brody · comment: Brody (try-it, 2026-11-04): 'i checked preview, its approved' — the M1 round-2 batch on the test link approved (= happy: finish and merge). Open choices kept as built.
- 2026-11-04 22:54 · claude · status: In Progress → QA
- 2026-11-04 22:56 · claude · comment: QA gate (M1 round 3, rebased onto staging 4d43989): tracker valid · tk 13/13 · web 203/203 · typecheck · build · engine 92/92. Dawn Garden at stones 0 and 8 re-shot on the rebased build (pale → colour + magic), no page errors.
- 2026-11-04 22:56 · claude · status: QA → In Review
- 2026-11-04 22:57 · claude · comment: branch-review · feat/ptl-179-colour-music-return @ 2bf3581 · no findings (diff 19 files: no raw hex outside token blocks, no debug output, Reduce Motion paths present, no hard-coded copy; worldBeat QA hook is preview-only and the Dev · Isle row is ?dev-only — neither touches her save).
  Vibe check: relaxing · fun — magic coming back as pale pearl warming into colour, one voice at a time; nothing loud (beat 9 ≈ today's level).
- 2026-11-04 22:57 · claude · status: In Review → Ready to Merge
- 2026-11-04 22:57 · claude · comment: merged to staging as 8a6b8b8 (Brody's approval, M1 round 3). playtest: Brody felt it on the test link (standing in); Player One hears it at the next release.
- 2026-11-04 22:57 · claude · status: Ready to Merge → Done
