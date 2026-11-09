---
id: PTL-181
title: "Mist Lake: the third isle (the place)"
status: Done
priority: high
project: web
milestone: M1 First Bloom
labels: [design, audio, feature, delight, playtest]
assignee: art-director
estimate: 5
parent: null
blocked_by: [PTL-180, PTL-195]
branch: feat/ptl-181-mist-lake
created: 2026-11-02
updated: 2026-11-08
---

## User story

As Player One, I want to cross into Mist Lake and find it hushed and still: the music softens to its pad and chimes, and my notes come back to me from the water. I wake it one stone at a time, a great water lily in the sky, until the mist rolls back and the Road runs on.

## Acceptance criteria

- [x] **The place.** Mist Lake per world-bible §3.3, drawn in the Blossom Isles look from the approved Mist Lake boards: a great water-lily isle cupping a still pool, a round pavilion on stilts with its paper lamp, golden-tipped reeds, lily pads, pearl stepping stones, banks of mist, a grey heron and two dragonflies. 9 restore beats (`audio/places/mist-lake.json`); each wakes its magic, its colour and one quiet voice.
- [x] **The hush.** At Mist Lake, whatever track she has chosen thins to its pad and chimes over the lake's lapping water. Each stone still adds one quiet voice under the hush (the hum, glints, soft footsteps, the heron, the melody faint and high), never drums or the full melody. The Rush there rises as a tide, not drums. The hush lifts for good at the finale. Home, Today's Bloom and Quiet Play keep their own music.
- [x] **The echo.** On Mist Lake's nine boards, each digit placed comes back from the water about a beat later: softer, on the beat, in key with the chord, never louder than her note, and the same for a right or a wrong digit. A faint ripple on her cell shows it.
- [x] **Getting there.** The crossing from Dawn Garden through the Gate on every visit (PTL-180's); the first time, PTL-195's arrival instead (made Mist Lake's own by PTL-202).
- [x] **Keepsakes and the view from home.** The postcard (its own picture) and the mist pearl at the finale (PTL-183); Mist Lake seen far off from the Home Isle, waking with her.
- [x] **After the finale the Road stays open** (Brody, 2026-11-02: "open it all"). She stays on the restored lake, the Road runs on into the misty sky, and each later chapter's nine stones float along it until that place is drawn. Today's Bloom and Quiet Play are unchanged.
- [x] **No egg in the reeds on the web.** It's native and arrives at Christmas (secret S10, by key only).
- [x] **Light on her iPhone:** within the Home Isle's counts of shapes and loops, no filters; the echo leaves no sound parts behind; the WebKit soak stays flat. *(As built: 362 shapes, 22 loops at beat 9 vs Home 441/26; soak variants L and IL flat; board play grows in headless WebKit on staging too — PTL-188, outside this ticket.)*
- [x] **Split (Brody, 2026-11-07):** the arrival's own version and the Duet finale are PTL-202 ("Arriving at Mist Lake & the Duet"); both reach her in one release.

## QA test points

- Listen check of the hush and the echo: phone speaker and headphones, all three tracks, slow play, fast play and the Rush.
- Screenshots read against the Mist Lake boards: beats 0/5/9 by day and 9 in Moonlight, the crossing there and back, the echo ripple on a board, the distant isle from home, the postcard, the Road after chapter 3; WebKit beats 0/9; no console errors.
- WebKit soak variants E and L, and I re-run with Mist Lake.
- Vibe: chill · relaxing · fun (wonder)

## Plan

### Approach
Mist Lake is the journey's deliberate rest. After the climb up Petal Steps she reaches a still pool held in a great
water lily floating in the sky. The music draws back to a hush, and every note she places is answered by the water a
beat later. She wakes it one stone at a time.

**Split (Brody, 2026-11-07), exactly like Petal Steps.**
- This ticket is **Mist Lake, the place** (parts 0–10 below, estimate 5).
- **"Arriving at Mist Lake & the Duet"** (estimate 3) is blocked by this one. It makes the arrival Mist Lake's own
  (Petal teaches the echo without words, "Shh… listen.") and builds the finale, the Duet.
- The arrival and the Duet happen only once each, so she must never reach Mist Lake on a build without them: the two
  tickets reach her **together, in one release**.

**It's a third place in machinery that already exists, not a new system.** As built:
- PTL-180 built the per-place Road: `ROADS`, `worldForChapter`, `stayingIn` and `specOf` in `web/src/places.ts`; the
  place files and `placeForChapter` in `web/src/restore.ts`; the shared Road parts in `web/src/ui/roadArt.ts` and the
  drawing context in `web/src/ui/paint.ts`; the crossing, the stay after a finale and the distant isle in
  `web/src/ui/home.ts`; a place's own bed (`music.setBed`).
- PTL-195 (built, merging before this one branches) built the once-per-place arrival (`web/src/ui/arrival.ts`,
  `arrivalDue` / `sawArrival` and the `arrivals` memory in `web/src/petal.ts`, `welcome()` / `landOn()` in `home.ts`)
  and the finale moments (`web/src/ui/moments.ts`, the pure timings in `web/src/moments.ts`).
- Mist Lake adds one `ROADS` entry, one place file, one drawing, and two new sound behaviours: **the hush** and **the
  echo**. A few spots in `home.ts` and `world.ts` still name Petal Steps directly; they become small per-place tables
  (part 1).

It's drawn only in Blossom, with PTL-197's toolkit (`web/src/ui/blossom.ts`), the bloom colours and their pale twins.

#### 0. A design pass first (Claude Design, for Brody's one look before any build)
The art director draws a canvas, **"Petal — Mist Lake"**:
- built on the Petal design system (v8, the bloom colours), the way "Petal — Petal Steps" was;
- drawn by a new generator, `blake.py`, on PTL-197's shared `bcore.py` (`design/handoffs/2026-11-05-blossom-isles/generator/`),
  the way `bsteps.py` drew Petal Steps;
- design work only, so it can start as soon as Brody says "yes, start the design pass". The mockups stay off Player
  One's phone.

| Board | Shows |
|---|---|
| `Main` | beat 9 by day: full colour, the lily rings open, the Road running on into the mist |
| `Beat0` | all pale in the hush: thick banks of mist, the lily pearly, Petal on stone 1 |
| `Beat5` | five beats awake: ripples, the mist thinned, lily pads, the lamp lit, dragonflies |
| `Moonlight` | beat 9 at night: the moon in the pool, the lamp warm, the lilies faintly luminous |
| `Duet1`–`Duet4` | PTL-202's finale: Petal listening on a lily pad · ring 1 opens with phrase 1 · ring 3 open, full colour, Petal's loop · the mist rolls back, the Road shown |
| `Arrival` | PTL-202's four arrival frames in Mist Lake's version (the lake's echo of Petal's two notes in frame 3) |
| `EchoBoard` | a Mist Lake board: her tap, then the ripple on her cell a beat later (3 small frames; the board's own look unchanged) |
| `DistantIsles` | the Home Isle with Petal Steps, and Mist Lake smaller and hazier beyond it |
| `Postcard` | Mist Lake's postcard and the mist pearl on the scrapbook page |
| `RoadOnward` | chapter 4 on the web: the restored lake with the next nine stones floating on into the mist |

#### 1. Places become three (from PTL-180's two)
- **`web/src/places.ts`:** `WorldId` gains `'mist-lake'` and `ROADS` gains its entry. Each `Road` gains three fields
  so nothing in `home.ts` assumes Petal Steps:
  - `foot`: where Petal comes in as the place appears (today one constant, `ROAD_FOOT` in `home.ts`, at Petal Steps'
    lower left);
  - `hour`: the sky's light there (`root.dataset.world`: `steps` for late morning, `lake` for veiled noon; none at Dawn
    Garden);
  - `onward` (Mist Lake only): nine floating stones for the chapters beyond (part 8).
  - Its zoom shares PTL-180's rule: `stepsUnitPx` becomes `roadUnitPx(k, w, h)` (Petal Steps 1.08, Mist Lake about
    1.05 — the boards decide).
- **`worldForChapter`:** chapter 1 (code 0) Dawn Garden, chapter 2 (code 1) Petal Steps, chapter 3 onward (code 2+)
  Mist Lake. The old fallback, Dawn Garden's path borrowed for later chapters, retires. **`specOf`** reads all three.
- **`stayingIn` is unchanged** and already does the right thing:
  - after Petal Steps' finale she stays on the restored Petal Steps (the next chapter's world is Mist Lake);
  - after Mist Lake's finale there's no "stay": chapters 4–9 are Mist Lake's own Road onward, so she's simply still
    there (part 8).
- **`web/src/restore.ts`:** `MIST_LAKE` joins `PLACE_SPECS`; `placeForChapter(2)` → Mist Lake. `PlaceSpec.track` may be
  `null` (no signature track), with two new optional flags, `hush` and `echo`. `distantSteps` becomes
  `distantPlace(spec, journey, preview)` (Petal Steps' answers unchanged).
- **`web/src/ui/home.ts`:** the Petal Steps-only spots become per-world:
  - `svgOf` builds whichever world is asked for, the first time (`stepsEl` becomes a small map);
  - `showWorld` and PTL-195's `welcome()` set the hour from `ROADS[w].hour`;
  - `landOn` brings Petal in at `ROADS[w].foot`;
  - `soundSync` passes the place's hush and echo to the music (parts 4–5); the sky's sakura stay Petal Steps' only;
  - `distant()` draws both distant isles (part 7).
  Dawn Garden's and Petal Steps' behaviour doesn't change; their tests and the byte-identical Dawn Garden snapshots
  (`web/test/fixtures/`) keep passing.
- **The arrival, in this ticket.** PTL-195's `welcome()` is already generic: the first time she reaches Mist Lake it
  plays the four beats, and with a `null` track `arrivalTrack` simply switches nothing. Making it Mist Lake's own (the
  line, the echo of Petal's notes, the ripple) is PTL-202.

#### 2. How Mist Lake looks, as a flower isle (world-bible §3.3, drawn in Blossom)
- **A great water lily floating in the sky.**
  - Two rings of long, pointed petals: pearl, blushing lilac at the base, with a breath of pink at the tips.
  - They cup a still pool of dew in the flower's heart. That pool is the lake.
  - A round, notched lily pad lies beneath like a saucer (in place of sepals), and the stem curls down into the
    clouds.
- **Golden-tipped reeds** stand round the pool like the lily's stamens, in clusters at its left and right.
- **The pavilion:** a little round pavilion on slender stilts in the water, at the back right, with a lily-bud roof in
  lilac (so it isn't the Teahouse's bellflower) and a round paper lamp hanging inside.
- **In the water:**
  - a short jetty reaching toward the front;
  - pearl stepping stones under the surface (they rise at beat 6);
  - lily pads drifting, each with a closed bud; the buds make three rings round the pavilion (`LILY_RINGS`, part 2's
    data, so PTL-202 can open them ring by ring);
  - an ordinary, gentle reflection of the pavilion: a few soft shapes, not a mirror copy, nothing impossible.
- **Inhabitants:** a soft grey-lilac heron in the left reeds that dips its head now and then; two dragonflies with
  pearl wings.
- **Composition (the "rest" in the colour script).** Dawn Garden is a round flower and Petal Steps a tall zigzag climb.
  Mist Lake is **wide, low and still**: one broad lily in the lower middle of the same 393×560 frame, flattened a
  little more than the other isles so it reads as lying calm. Above it, a big open sky crossed by two long horizontal
  banks of mist, one behind the lily and one low in front. The pavilion is the one upright accent; the reeds give a soft
  vertical rhythm.
- **The Road through it.**
  - It arrives from the left (the journey reads left to right, and Petal Steps' Road leaves to the right).
  - Nine golden seed-stones run round the pool's near rim: three across the left petals, three along the front, two on
    the right. The ninth waits at the jetty, facing the pavilion.
  - The Road onward leaves from the back right, rising into the mist.
  - Exact positions come from the approved `Main` board, as Petal Steps' did, nudged where needed so the 44 pt tap areas
    never meet.
- **Light: noon in mist.** No direct sun: a pale pearl disc high behind the haze, diffuse light from above, almost
  shadowless, rim light all round. The hour moves on with the journey: Dawn Garden's low dawn sun from the left, Petal
  Steps' late morning from the upper right, Mist Lake's veiled noon (`:root[data-world="lake"]`: the sky's disc and the
  Road's light wash move high and soften). The only warm notes are the lamp, the reed tips, the seed-stones and Petal.
- **Colours: all from PTL-197's bloom family.**

| Role | Tokens |
|---|---|
| Lily petals: lit, base, tips, underside | `bloom-chime` (pearl) / `bloom-bell-light` → `bloom-bell` at the base / `bloom-petal-light` tips / `bloom-chime-shade`; rim light `bloom-rim` |
| The great pad beneath, lily pads | `bloom-meadow-light` / `bloom-meadow` / `bloom-sepal`; stem `bloom-sepal-deep` |
| Pool, ripples, gloss | `bloom-water`, `bloom-dew` |
| Reeds | `bloom-sepal` / `bloom-sepal-deep`; tips `bloom-pollen` / `bloom-pollen-deep` |
| Pavilion | roof `bloom-bell-light` / `bloom-bell` / `bloom-bell-deep`; posts and jetty `bloom-cream` / `bloom-cream-shade`; lamp `bloom-window` |
| Stepping stones | `bloom-chime` / `bloom-chime-shade` (pearl, so they never read as Road stones) |
| Heron, dragonflies | `bloom-chime-shade`, `bloom-bell-deep`, beak `bloom-pollen-deep`; wings `bloom-dew` |
| Lilies | open: `bloom-chime` with `bloom-petal-light` blush and `bloom-pollen` hearts; buds `bloom-bell-light` |
| Seed-stones, sky, clouds, mist | as PTL-197: `bloom-pollen*`, `bloom-sky-*`, `bloom-cloud*`; mist = radial puffs, no blur (`roadArt.ts`) |

- **No new tokens expected.** If the pool needs a deeper blue for depth and reflection, the design pass may add one,
  `bloom-water-deep` (Dawn and Moonlight values with its pale twin): design system v9, and the only colour Mist Lake
  could need. Moonlight comes from the bloom night values. No hex in the art.
- **The art risk: pale on a pale place.** Pearl petals barely change between sleeping and awake (the pale twin of
  near-white is near-white). So waking reads through two things, and the `Beat0` and `Beat5` boards prove it before
  anything is built:
  - **the mist thinning:** Mist Lake starts with denser banks than any other place, and each beat clears its spot;
  - **the coloured accents returning:** the lilac bases, the mint pads, the blue pool, the golden reed tips, the warm
    lamp.

#### 3. The nine beats (`audio/places/mist-lake.json`)
Same shape as `dawn-garden.json` and `petal-steps.json`, with Mist Lake's fields:

```jsonc
{
  "id": "mist-lake", "name": "Mist Lake", "chapter": 2,
  "track": null,        // no signature track: her music-box choice plays, hushed (world-bible §3.3)
  "ambience": "lake",   // its own bed: lapping water, ripple notes, a far-off heron
  "hush": true,         // pad + chimes until the finale (part 4)
  "echo": true,         // her notes come back from the water (part 5)
  "beats": [ …nine: id, name, colour, voice… ]
}
```

- The **same nine voices** as the other places, in its own order, and **no new flavours** (the lake bed makes its own
  ripples and heron; the hush shapes the rest). `checkPlace` and PTL-180's check still hold: nine beats, every voice
  from `VOICE_LIST`, none repeated, the last `full`.

| Beat | Magic that returns | Colour comes back to | Voice | What she hears (under the hush) |
|---|---|---|---|---|
| 0 | — | nothing yet: the lily pearly-pale under thick mist | the hush | her track's pad, very soft; the lake lapping far off |
| 1 ripples | ripples bloom where she taps the water (a ring, and one soft chord tone the lake echoes) | the pool | `fountain` | the lapping comes close; a round ripple note now and then |
| 2 mist | the mist lifts a little (the front bank thins) | the outer petals (lilac bases, blush tips) | `pad` | the pad warms |
| 3 lily pads | lily pads drift in, each with a closed bud | the lily pads and the great pad beneath | `bells` | chimes: a chord tone now and then |
| 4 lamp | the pavilion's paper lamp glows | the pavilion and its jetty | `bass` | **the lake hums**: a soft, low hum on the chord roots (the postcard's "Listen… the lake hums.") |
| 5 dragonflies | two dragonflies dart and hover | the inner petals cupping the pool | `arp` | glints: one high chord tone every other beat |
| 6 stones | pearl stepping stones rise from the water to the pavilion | the stepping stones, the stem | `piano` | two soft chord tones answer each chord change, like footsteps |
| 7 reeds | the reeds sway and whisper; the heron arrives | the reeds and their golden tips | `finches` | the heron's far-off call comes close: two soft, low notes now and then |
| 8 stars | the reflection shows stars in daylight (a few twinkles in the water) | the reflection and the pool's gloss | `motif` | the melody, faint and high on the chimes, as if the stars in the water were humming it |
| 9 | the finale (the Duet, second ticket); here the lily rings open and the last mist rolls back | full colour | `full` | the hush lifts: the whole song |

- **World-bible fix.** Beat ⑨ was "the Mirror" and becomes **the Duet**. Beat ⑧'s stars are light, not geometry, so they
  stay.
- **The bed belongs to the place** (PTL-180's rule, as built): she hears the lake at Mist Lake and on its Journey boards
  (a board keeps the bed of the world it was opened from). Home, Today and the Teahouse keep the track's own bed. A
  place bed wins over the track's, so the lake plays even with Music Box Dreams (whose own bed is none).
- **The finale in this ticket** is PTL-179/180's plain one: the last mist lifts, the lily rings open with the wash, the
  music resolves home with the motif on the bells (`music.finale`), "Oh — it's singing!", the postcard, then "Cloud
  Library" is named. PTL-202 replaces the middle with the Duet, as PTL-195 did for Petal Steps.

#### 4. The hush
- **What it is.** At Mist Lake her chosen music keeps its key, chords and tempo but steps back to its **pad and
  chimes** over the lake. Each stone still adds one quiet voice from the table above (Brody, 2026-11-07). The voices
  that would carry the song are held "under the water", low, soft and dark:
  - the hum at about a third of the bass's usual level;
  - glints every other beat, never flowing;
  - the melody only faintly, high on the chimes.
- **It is never** drums, a walking bass, the arpeggio flowing, or the full melody.
- **On Mist Lake's boards** the music is the pad, the chimes, her notes and the lake's echo. The board still answers her
  filling it, quietly: from half full the lake begins to **hum** (the soft low root). The bass, arpeggio and melody
  don't enter by fill, so the echo is the melody. Everything else on the board is hers and unchanged: the placement
  note, the finished-row arpeggio, the finished-digit shimmer, the blush's sigh, the solved cadence.
- **The Rush at Mist Lake is a tide, not drums** (Brody, 2026-11-07). The water swells, the chimes quicken to 8ths of
  chord tones, the tempo nudges up as usual and the echo brightens a little. The lift is a swell and a shimmer: no beat
  layer (no brushes, no glockenspiel waltz), no walking or bouncing bass, no brush roll.
- **It lifts for good at the finale.** The hush applies only while Mist Lake isn't fully woken. It comes from her
  Journey (`restoredBeats`, never saved, only moving forward), so once lifted it never returns. Chapters 4–9 on the
  restored lake play the full song.
- **How it's built.**
  - Pure, in `web/src/audio/soundscape.ts`: a ceiling, `soundscape(voices, flavours, { hush })`, and the board side of
    `layerTargets` (a `hush` input: pad, plus the hum from half full).
  - The engine (`web/src/audio/engine.ts`) turns it into the slow fades on the layers it already has. `setWorld(voices,
    flavours, { hush, echo })` carries it, called from `home.ts`'s `soundSync` with the place's flags while it's
    unrestored. A flag holds the Rush's beat and its moving bass.
  - With Music Box Dreams, whose bass is a pizzicato, the hum is the lake's own soft sine on the root (the existing
    `sineBass`), so it's always a hum, never an oom-pah.
  - No new long-lived audio parts.
- **The lake bed:** `ambience('lake', …)` in `web/src/audio/instruments.ts`, a third kind beside the garden and the rain:
  - a soft low wash with a slow swell, like small waves against the lily;
  - round ripple notes on scale tones while it's close;
  - now and then the heron: two soft, low scale-tone notes, rare even when close.
  - One bed. When she leaves the place it's stopped and disconnected (PTL-180's `setBed` swap, which waits for a stalled
    clock).

#### 5. The echo: her notes come back from the water
- **What she hears.** When she places a digit on a Mist Lake board, the same note comes back about **a beat later**:
  - on the music's own grid: the first 8th at least ¾ of a beat after her tap;
  - fitted to the chord sounding at that moment (`fitToChord`), so it's always in key, even across a chord change or
    the solved cadence;
  - **softer** (about a third of her note's loudness, ≈ −10 dB, never louder), **a little darker**, with more reverb;
  - **from the mirrored side:** her note leans toward its column, and the echo leans the other way, like a note
    crossing water;
  - a pale copy of the instrument her placement uses in the playing track (the track's `sfx.place`: the music box in
    Music Box Dreams, the pluck in the others).
- **What echoes:** every digit placed on the board, one echo per note.
  - **Identical for right and wrong digits**, so in Purist it never gives an answer away. (In Gentle a wrong digit still
    blushes and floats away, PTL-191; its echo sounds like any other.)
  - **Never echoed:** pencil marks, erasing, the finished-row arpeggio and the blush's sigh. A mistake's sigh is never
    repeated back to her.
  - Taps on the water in the Road view (from beat 1) echo too.
  - Only Mist Lake's own nine boards (and the Road view there) while it's unrestored; never Home, Today, Quiet Play or
    chapters 4–9.
- **Never cluttered:** at most one echo per 8th, at most 4 waiting, any still waiting dropped when she leaves the board.
  With fast play the lake answers some notes: never a stutter or a pile-up.
- **Seen as well as heard.** A faint ripple ring spreads on her cell when the echo sounds, so it shows with the sound
  off. It's a class on the cell (`web/src/ui/play.ts`, like the existing `ripple` on a finished house), timed by the
  delay `music.place()` returns; no new elements. Reduce Motion turns it into a soft glow. The board's look is otherwise
  unchanged.
- **No haptic on the echo:** she feels her own tap only.
- **Built on the existing engine, inside the iPhone memory rules (PTL-188 / 188b):**
  - **Waiting echoes** sit in a tiny queue of notes and grid steps, rung by the engine's existing 25 ms `tick()` just
    before they sound, the way PTL-195's Chime Tree chimes are (`chimesDue` / `ringChimes`): fitted to the chord then,
    let go if the clock has left them behind or the track has changed. No timers per note.
  - **Each echo is a light note** (`light: true`: one oscillator, one gain) that cleans itself up, like the Rush's
    arpeggios. Echoes are never `must`, so under the 48-voice budget they give way before her own notes ever could.
  - **The only new lasting parts** are three, made once when the music starts (like the finished-digit pad): the echo's
    volume, its darkening filter and its reverb send.
  - QA: `__petal.music.echoLog` (each echo's time, note and chord), like PTL-195's `chimeLog`.
- **Loudness**, measured after the limiter the way PTL-179 measured the Isle (staging's home: −19.5 dBFS RMS):

| Measurement | Target |
|---|---|
| The hushed lake at beat 0 | 2–5 dB under the Isle (quiet, never "broken") |
| Mist Lake at any beat before the finale | never above the Isle |
| A Mist Lake board half full, steady placements and echoes | at or under a Dawn Garden board at the same fill |
| Each echo's peak | at least 8 dB under her note |

#### 6. Getting there: the crossing
- **PTL-180's crossing, on every visit in chapter 3:** Gate → mist sweep → Mist Lake rises from just below
  (`landOn`, `FROM_BELOW`), Petal coming in at Mist Lake's Road foot on the left. Under the mist Dawn Garden goes and the
  lake comes; the track's bed fades into the lapping and **the hush lands over two bars**. Back home it reverses. Reduce
  Motion cross-fades. Back from a board she's simply at the lake.
- **After Petal Steps' finale** she rests on the restored Petal Steps (PTL-180's stay, as built). Her next tap on the
  stone or Petal goes on to Mist Lake: the first time, the arrival (PTL-195's `welcome()`, made Mist Lake's own by the
  second ticket); afterwards the crossing.
- **If she's partway into Mist Lake when this ships** (she reached chapter 3 on the old borrowed path), the arrival
  plays the first time she opens the Road there, with the beats she has earned in colour (PTL-195's rule). **If she's
  already past it**, no arrival: her back-filled postcard upgrades to its picture and the distant isle is in colour.

#### 7. Postcard, keepsake and the distant isle
- **Postcard (PTL-183).** `mistLakePicture()` is the restored lake in flat colours (no defs, no ids, no hex), as PTL-197
  and PTL-180 do postcards, with its own crop (`LAKE_CARD_VIEW`): the pavilion with its lamp lit, the lily rings open,
  the reeds and the heron, and the mist rolling back under a pearly noon sky. It's registered in `PICTURES` in
  `web/src/ui/postcard.ts`, the `tint-mist-lake` stand-in retires, and a card she already has upgrades by itself.
- **The keepsake** (the mist pearl on its shell) and the line on the back ("Listen… the lake hums.") already exist from
  PTL-183. No change.
- **From the Home Isle** (the `DistantIsles` board): Mist Lake floats far off, smaller and hazier than Petal Steps and
  beyond it along the Road onward.
  - A miniature of about 20 shapes (`mistLakeMini()`): the lily, the pool, the pavilion's roof and a wisp of mist. Not
    the drawing shrunk.
  - It appears only once she reaches Mist Lake, pale, and wakes beat by beat with its own awake classes, switched only
    when they change (`distant()` in `home.ts`, as Petal Steps' does).
  - Full colour after the finale, with the lamp lit at night. Not tappable until the Sky Chart (PTL-182). Nothing
    appears before she gets there.
  - The Home Isle's title stays "Dawn Garden" (PTL-180's decision).

#### 8. The Road after Mist Lake (Brody, 2026-11-07)
"Open it all" means no wall: she plays on into chapters 4–9 on the web. Those places aren't drawn on the web yet.
- **She stays on the restored Mist Lake.** Petal waits at the jetty, and the Road's golden seed-stones run on from the
  back right up into the misty sky.
- **The current chapter's nine stones float along it** (`ROADS['mist-lake'].onward`), with that chapter's name on top
  ("Cloud Library"…, `chapterName`). They keep their usual states (done, current, future) and Petal hops along them; her
  next stone is the first floating one.
- **In code:** `worldForChapter` gives Mist Lake for every chapter from 3 (code 2) on. `worldState` / `applyWorld`
  (`web/src/ui/world.ts`) and `perchOn` learn an "onward" state: past Mist Lake's own chapter the place shows fully
  restored and the playable stones are the onward nine (drawn by `roadStones` in `roadArt.ts` as a second group, shown
  only then). A later finale there uses the existing same-world path in `playArrival` (the stones reset to the next
  chapter's nine).
- **Sound and boards:** no beats and no new voices; the restored lake's full song plays with its lake bed. Boards there
  have normal music: the echo belongs to Mist Lake's own nine puzzles.
- **Each later finale** still sends its postcard (PTL-183's tinted picture until that place is drawn).
- **When a later place is drawn** (Cloud Library…), it simply takes over its chapter in `worldForChapter`.
- Cloud Library for the web is decided after she has felt Mist Lake (a Backlog note; not this ticket).

#### 9. The egg stays native (Christmas)
- The web build draws no egg and nothing that hints at one: no glint in the reeds, no empty nest, no word. The boards
  don't draw it, and a test checks that Mist Lake's drawing and strings carry none.
- It lives in the native app (secret S10 in `secrets.md`, companions ticket PTL-146), referred to by key only.

#### 10. Light on her iPhone (PTL-188 rules)
- **Shapes merged** by PTL-197's rule: lilies by ring and state, reeds by colour, the reflection a few shapes.
- **A test keeps Mist Lake within the Home Isle's counts** (441 painted shapes, 26 loops at beat 9; Petal Steps came in
  at 367 and 24) and checks it has no filters.
- No animated blur, no CSS filters, no colour values changed every frame.
- **Loops on the idle lake:** the lamp's glow, the dragonflies (2), the heron's rare head-dip, the stars in the
  reflection (2 alternating groups), the reeds' sway (1). About 7, plus Petal and the stones' halos as everywhere. A
  finished place's halos rest still (`.passed`), as PTL-180 built.
- One world drawn at a time (PTL-180): Mist Lake is built the first time it's needed, before the first crossing moves,
  and `hidden` whenever she isn't there.
- Echo and lake-bed memory as part 5. Petal Steps idles at about 46% GPU in WebKit (any motion repaints the whole SVG);
  Mist Lake should match it, not exceed it.

**Out of scope:**
- the arrival's own version and the Duet (PTL-202);
- the egg (native, S10);
- Mist Lake's lore line found in the world;
- the heron visiting the Home Isle (PTL-179's "friends return" follow-up);
- revisiting restored places (the Sky Chart, PTL-182);
- drawing Cloud Library and later places on the web (Brody's call after Mist Lake);
- an echo option anywhere else.

### Files / areas
**Data and sound:**
- `audio/places/mist-lake.json` (new): chapter 2 in code, `track: null`, `ambience: "lake"`, `hush`, `echo`, the nine
  beats. Shared, so the native app reads it at Christmas.
- `web/src/restore.ts`: `MIST_LAKE` in `PLACE_SPECS`; `PlaceSpec.track` may be `null`, optional `hush` / `echo`;
  `hushed(spec, journey)`; `distantSteps` → `distantPlace(spec, journey, preview)`.
- `web/src/audio/soundscape.ts` (pure): the hush ceiling for the Isle and the board (`soundscape(…, { hush })`,
  `layerTargets`); echo timing (`echoStep`).
- `web/src/audio/theory.ts`: the echo's note (`echoNote`: fitted to the chord at its time).
- `web/src/audio/instruments.ts`: `ambience('lake', …)` (wash, ripples, heron).
- `web/src/audio/engine.ts`: `setWorld(…, { hush, echo })`; the echo bus (made once); the echo queue rung by `tick()`;
  `place()` books an echo and returns its delay; the hush flags on the Rush (no beat, no moving bass); `recentDigits`
  (memory only, for PTL-202's Duet); `echoLog` (QA).

**Drawing and places:**
- `web/src/places.ts`: `WorldId` + `'mist-lake'`; `ROADS['mist-lake']` (stones, beat spots, mist, focus and zoom, `foot`,
  `hour`, `pool` for beat 1's taps, `onward`); `foot` / `hour` on the other two; `roadUnitPx`; `worldForChapter`,
  `specOf`; `perchOn` for the onward stones.
- `web/src/lilies.ts` (new, pure): `LILY_RINGS`, read by the drawing and by PTL-202's Duet (the way
  `web/src/boughs.ts` serves the Chime Tree).
- `web/src/ui/mistLake.ts` (new): the drawing, ported from `blake.py` with the toolkit. Every scenery shape tagged with
  its beat (`data-rg`), each beat's gradients inside its tag; the lily rings carry `data-r` 1–3; `mistLakeMini()` and
  `mistLakePicture()` / `LAKE_CARD_VIEW`.
- `web/src/ui/blossom.ts`: may gain a pointed-petal `lily()` and `rippleD()`. `web/src/ui/paint.ts`: Mist Lake's
  gradients (pool, lily) in `GR`.
- `web/src/ui/roadArt.ts`: the onward stones as a second group.
- `web/src/ui/world.ts`: `lakeSvg()`; `worldState` / `applyWorld` with the onward state.

**Screens:**
- `web/src/ui/home.ts`: the per-world tables (part 1); the Road shows Mist Lake from chapter 3 and its onward stones
  after; taps on the pool (a ripple, a chord tone and its echo); the distant isles.
- `web/src/ui/play.ts`: the echo ripple on her cell at the delay the engine reports.
- `web/src/ui/canvas.ts`: `FX.ripple(x, y)` for taps on the water (no new per-frame work).
- `web/src/ui/postcard.ts`: register Mist Lake's picture; drop its tint.
- `web/src/styles.css`: Mist Lake's shapes, loops and awake classes; `:root[data-world="lake"]` (veiled noon); the
  distant isle; the echo ripple on a cell; Reduce Motion. No new colour tokens (unless `bloom-water-deep`, part 2).
- `web/src/strings.ts`: nothing new. The world's VoiceOver label and the Dev · Place pill read the place name from
  `ROAD_PLACES` (`web/src/puzzles.ts`), as PTL-180 built.

**Dev and tests:**
- `web/src/ui/sheets.ts`: **Dev · Place** gains Mist Lake (?dev only). As PTL-180 built, a board opened from the Road
  keeps the bed (and now the hush and echo) of the world on screen, so the echo can be tried without moving her save.
- `web/src/main.ts`: `__petal.devPlace('mist-lake')`; `__petal.cross()` works for Mist Lake.
- `web/scripts/soak.ts`: **E** Journey play on a Mist Lake board (an echo on every note); **L** idle on the restored lake
  at beat 9, and on the onward Road; **I** re-run with Mist Lake.
- Tests: `web/test/mistLake.test.ts` (new). Extended: `restore.test.ts` (place file, `placeForChapter`, soundscape
  hush), `places.test.ts`, `petalSteps.test.ts` (the "later chapters → the fallback" and `stayingIn` cases change as
  expected), `audio-lifetime.test.ts` (echo and bed).

**Docs and design:**
- `docs/game-design/world-bible.md`: §3.3 rewritten (Look in Blossom, the ordinary reflection, beat ⑨ the Duet, "as
  built"); §6 "Week 3 · The Mirror" → the Duet; §7 strike the cloud wall (web item 5, and the native "cloud wall
  parting").
- `docs/game-design/audio.md`: a new §4d "The hush and the echo", a named exception to §4c's "the world never changes the
  board's music"; the lake bed.
- `docs/devlog.md`.
- `design/handoffs/<date>-mist-lake/`: the boards, README (with deviations), `canvas.json`, renders; `blake.py` added to
  the generator folder for reference.

### Design source
- **The source:** the Claude Design canvas "Petal — Mist Lake" (part 0), in Blossom on the Petal design system. Once
  Brody approves it, it's committed on this ticket's branch to `design/handoffs/<date>-mist-lake/` with a README and
  `canvas.json`.
- **Content:** world-bible §3.3 (as rewritten here). **Look:** `design/brief.md` § The look: Blossom Isles.
- **Expected deviations:**
  - shapes merged to stay within the Home Isle's counts;
  - the distant isle is a ~20-shape miniature, not the drawing shrunk;
  - stones nudged where their tap areas would meet;
  - the echo ripple is a class on the cell, not a new layer;
  - Petal drawn at the app's own size (as at Petal Steps).
- **Keep the boards away from Player One:** the place is a surprise on her journey.

### Non-code steps
- **Brody: "yes, start the design pass"**, then **one look at the Mist Lake boards** before the build. It can run while
  PTL-195 finishes.
- **Brody: where is she on the Road?** After the big release (PTL-201) she starts again at Petal Steps' first stone.
  Peek at the dots under the road button on her phone, without asking her: if she's within a few days of finishing
  Petal Steps, this pair should be ready (otherwise she plays chapter 3 on Petal Steps' stay and gets Mist Lake's
  arrival partway in, which still works).
- **Try-it** on the test link with `?dev`:
  - Set Dev · Place to Mist Lake and step Dev · Isle from 0 to 9. Listen about 20 s at each step, on the phone speaker
    and on headphones, in each of the three tracks.
  - Play a Journey board from there: digits slowly, then quickly; let the Rush come; put in a wrong digit (its note
    echoes, its sigh doesn't).
  - Cross out to the Road and back a few times. His Android is fine; an iPhone too if he can borrow one.
- **Player One feels it after "release"** (`playtest`), together with PTL-202: her link only changes on
  "release".

### Branch
`feat/ptl-181-mist-lake`, branched from `staging` after **PTL-195 merges** (PTL-180 is already in), squash-merged back
into `staging`. PTL-202 branches from `staging` after this one merges.
- **Blocked by PTL-180** (done) **and PTL-195** (Brody, 2026-11-07): Mist Lake builds on PTL-195's arrival, its
  `arrivals` memory and its finale code in `home.ts`, and Petal Steps' finale hands straight on to Mist Lake.

### QA
- **Unit tests (`bun test`):**
  - **The place file:** nine beats, every voice from `VOICE_LIST`, none repeated, the last `full`; `track` null, `hush`,
    `echo`, `ambience: "lake"`.
  - **Which world:** `placeForChapter(2)` → Mist Lake; `worldForChapter`: code 0 Dawn Garden, 1 Petal Steps, 2 and every
    later chapter Mist Lake. `stayingIn({2,0}, 'petal-steps', true)` → Petal Steps; `stayingIn({3,0}, 'mist-lake',
    true)` → null (the onward Road is Mist Lake's own).
  - **Restored beats:** Mist Lake's `restoredBeats` reads (2,0) → 0, (2,5) → 5, (3,0) → 9. Walking all 81 stones never
    lowers it, nor does merging two saves or cleaning a damaged one.
  - **The hush:**
    - on the Isle before beat 9: the bass never above the hum, the arpeggio never more often than every other beat, the
      melody only on the chimes, softly;
    - on a Mist Lake board: only the pad below half full, the hum from half full, never the arpeggio or melody by fill;
    - the Rush there: no beat and no moving bass;
    - at beat 9 the hush is gone; Home, Today, Quiet Play and chapters 4–9 untouched.
  - **The echo:**
    - lands on an 8th, between ¾ and 1¼ beats after the note;
    - fitted to the chord sounding then, in key for all three tracks and every chord (the Rush's faster harmony and the
      solved cadence included);
    - at least 8 dB quieter than her note;
    - one per 8th, at most 4 waiting, dropped on leaving the board and on a track change;
    - never for marks, erasing, arpeggios or the sigh; **the same for right and wrong digits**;
    - a light note that cleans up: 200 placements → live sounds back to where they started, no lasting nodes added per
      note; a stalled clock books none.
  - **The lake bed:** stopping it disconnects the whole bed; ripple and heron notes are scale tones; 10 crossings swap
    the bed without leaking.
  - **Art:** every scenery shape has a beat from 1 to 9 and every beat has shapes; gradients inside their tags; every
    bloom colour used has its pale twin; no hex in `mistLake.ts`; stones and Petal untagged; within the Home Isle's
    budget; no filters; no egg.
  - **Road data:** nine stones whose 44 pt tap areas never overlap at the Road view's zoom; stone 9 at the jetty; the
    clearings on the place; the onward stones inside the view and clear of each other.
  - **Dawn Garden and Petal Steps unchanged:** the byte-identical Home Isle snapshots pass; Petal Steps' tests pass.
  - **The distant isle:** hidden before chapter 3, pale at (2,0), five beats at (2,5), full colour from chapter 4.
  - **Postcard:** Mist Lake's picture is flat (no defs, ids or hex).
- **Gate:** `scripts/tk validate`, tk tests, web `bun test`, `bun run typecheck`, `bun run build`, engine tests.
- **Screenshots.** Playwright WebKit, iPhone 15 Pro profile (393×852, laid over each board), plus Chrome at 375×812 and
  430×932. Each one opened and compared with its board:
  - Mist Lake at beats 0, 5 and 9 by day (Beat0, Beat5, Main), 9 in Moonlight, 0 at night;
  - beat 9 with a non-default theme chosen (the world keeps the Blossom look);
  - the beat 1 ripple tap; the beat 8 stars;
  - mid-crossing there and back, plus Reduce Motion;
  - a Mist Lake board with the echo ripple (3 frames, EchoBoard);
  - Home with the distant isles at (2,0), (2,5) and (3,0), day and night (DistantIsles);
  - the postcard in the finale and on its scrapbook page (Postcard);
  - the end of the finale, and chapter 4's Road onward (RoadOnward);
  - no console errors.
- **Listen check:** first by the engine's counters (`echoLog`, the live-sound counter) and a loudness measurement after
  the limiter (part 5's targets), then Brody.
  - Mist Lake beats 0–9 in all three tracks: one quiet voice per stone, fading in on the next bar; nothing out of key.
  - A board: slow play, each note answered about a beat later, softer, from the other side; fast play, never a stutter;
    the Rush as a tide; the sigh never echoed.
- **WebKit soak** (`web/scripts/soak.ts`, iPhone 15 Pro), side by side with staging:
  - **E** (8 min of Mist Lake board play): memory levels off like variant A's; live sounds stay under about 30.
  - **L** (idle on the restored lake, then on the onward Road): CPU and memory no worse than Petal Steps' idle (I).
  - **I** re-run with Mist Lake: memory flat, the bed swapped cleanly.
- **Playtest** (`playtest`): Brody on the test link, then Player One after the release. "Did the lake feel like a quiet
  pause? Did the echo make you smile, or ever get in the way?"

### Vibe check
- **Girly:** a pearl-and-lilac water lily, blush-tipped petals, a paper lamp, dragonflies, a mist pearl.
- **Chill:** the hush, still water, long banks of mist. It's the journey's deliberate rest.
- **Relaxing:** fewer sounds, and every note answered gently. It arrives just as puzzles start asking a little more
  (PTL-191's curve), and the quiet helps her think.
- **Fun:** the lake sings back, like playing with the water. Ripples where she taps, stars in the daytime reflection,
  and the Road running on into the sky.
- **Calm risks and how they're handled:**
  - **The echo could feel like clutter:** one per 8th, softer, darker, at most 4 waiting, never on marks, arpeggios or
    the sigh. Brody listens with fast play.
  - **The hush could feel like the sound broke:** the pad and the lake bed are always there, each stone still adds a
    voice, a loudness floor keeps it 2–5 dB under the Isle (never silent), and PTL-202's arrival teaches it.
  - **The echo must never be a hint:** every placed digit echoes the same, so Purist stays pure.
  - **Drums would break the one quiet place:** the Rush rises as a tide here.
  - **Pale on a pale place:** the mist thinning carries the waking, and the boards prove it first.
  - **No spoilers:** no egg on the web, the mockups stay off her phone, nothing of Mist Lake shows before she reaches
    it.
  - **No new words** in this ticket; no counts or badges.

### As built (folded in at review, 2026-11-08)
Built as planned from the approved boards (`design/handoffs/2026-11-07-mist-lake/`). Where the build settled a detail:
- **The hush's loudness floor:** on the Road the hush lifts the music and the bed (never her cues) by 11.5 dB at beat 0, easing to 7 dB by beat 8, so the lake sits 2–5 dB under the Home Isle on all three tracks; Music Box Dreams is trimmed a further −2 dB at beat 0 and −5.5 dB after. A Mist Lake board is within 0.4 dB of a Dawn Garden board.
- **The echo:** lands on an 8th, ¾–1¼ beat after her note (at most four waiting, one per 8th), at about a third of her note's level (−10 to −23 dB measured); low-pass 1.5 kHz (2.3 kHz in the Rush), reverb send 0.7, mirrored pan, no haptic. Her note fitted to the chord sounding then (always in key). The cell's mist-blue ring rides the board's timers.
- **The Road onward:** a second `.path.onward` stone group; `worldState` (now pure, in places.ts) returns `onward` and respects the Dev · Isle preview.
- **WebKit tap mapping:** `toScreen` / `toIsle` go through `isleFrame()` from the world's box (WebKit's getScreenCTM ignores the camera transform) — also corrects zoomed-Road taps at Dawn Garden and Petal Steps.
- **Retired / added:** `tint-mist-lake` retired (Mist Lake has its own postcard picture); postcard gradients take an optional flat colour.
- **Kept for PTL-202:** `recentDigits`, `lakeNow`, `waterTap`, `LILY_RINGS`. Until PTL-202 the arrival at Mist Lake is Petal Steps' style (test link only).
- **Code review:** 8 findings, all fixed with failing-before tests (the big one: Home's bed stuck ~11.5 dB loud after a lake visit). Branch review: no findings.

### Decisions (Brody, 2026-11-07: "approved", the recommended answers)
- **Split like Petal Steps:** this ticket is the place (estimate 5); "Arriving at Mist Lake & the Duet" (estimate 3) is
  blocked by it; both reach her together in one release.
- **Each hushed stone still adds one quiet voice** under the hush (the hum, glints, soft footsteps, the heron, the
  melody faint and high), never drums or the full melody. **The Rush at Mist Lake is a tide, not drums.**
- **After Mist Lake** she stays on the restored lake, the Road runs on into the misty sky, and each later chapter's nine
  stones float along it until that place is drawn. Cloud Library for the web is decided after she has felt Mist Lake (a
  Backlog note).
- **Also blocked by PTL-195** (both halves).
- **The egg** stays native, for Christmas (S10, by key only).
- Design source: a Claude Design pass ("Petal — Mist Lake") before the build, for Brody's one look.
- Labels: `playtest`, `delight`.

## Activity

- 2026-11-02 21:48 · game-designer · created in Backlog
- 2026-11-02 21:48 · game-designer · blocked_by: +PTL-180
- 2026-11-02 21:48 · game-designer · comment: From the world bible (docs/game-design/world-bible.md), written after Brody: 'i really want this to feel like a journey, a magical world.'
- 2026-11-02 22:17 · claude · title: "Mist Lake + the cloud wall that waits for Christmas" → "Mist Lake: the third isle"
- 2026-11-02 22:17 · claude · comment: Brody (2026-11-02): no cloud wall — 'open it all'. The whole Road is available in the web app; drop the Christmas cloud-wall scope.
- 2026-11-05 07:52 · claude · comment: Acceptance updated (Brody, 2026-11-04): Mist Lake's finale has no illusion (the 'Mirror' that reflects a different isle is out); see the world bible's new Mist Lake finale.
- 2026-11-07 17:43 · brody · comment: Brody (2026-11-07, chat): 'approved' — the draft plan's recommended answers: split like Petal Steps (the place, 5 + arriving at Mist Lake & the Duet, 3, one release); each hushed stone still adds one quiet voice, the Rush is a tide not drums; keep Petal's 'Shh… listen.'; after Mist Lake she stays on the restored lake and the Road runs on into the misty sky with each chapter's stones; also blocked by PTL-195. Plans to be refreshed against PTL-180/195 as built before writing.
- 2026-11-07 17:54 · claude · plan written
- 2026-11-07 17:54 · claude · title: "Mist Lake: the third isle" → "Mist Lake: the third isle (the place)"
- 2026-11-07 17:54 · claude · labels: +delight +playtest
- 2026-11-07 17:54 · claude · blocked_by: +PTL-195
- 2026-11-07 17:54 · claude · status: Backlog → Awaiting Approval
- 2026-11-07 17:54 · claude · comment: Plan and description rewritten (2026-11-07) from the approved 2026-11-05 draft with Brody's answers, refreshed against PTL-180 as built and PTL-195's branch. Split: this ticket is Mist Lake, the place (5, incl. the Claude Design pass first); PTL-202 is the arrival and the Duet (3). Back in Awaiting Approval: the refresh changed six things she'd notice (listed to Brody in chat) — when the arrival plays (her next tap after Petal Steps' finale), a wordless Chime Tree finale once Mist Lake's arrival is due, the Duet ~12–15 s, a ripple instead of petals at the arrival's beat 4, the echo on her placement instrument, and Petal Steps' arrival style on the test link between the two merges.
- 2026-11-07 18:54 · brody · comment: Plan approved in chat (2026-11-07: 'approve 181 and 202'), including the six refresh changes listed in chat.
- 2026-11-07 18:54 · brody · status: Awaiting Approval → Ready for Development
- 2026-11-07 18:54 · claude · comment: Design pass started (Brody, 2026-11-07: 'yes start the mockups'): the art director draws the Mist Lake boards in Claude Design (Blossom) for Brody's one look before any build.
- 2026-11-07 19:17 · claude · comment: Design pass: Claude Design canvas 'Petal — Mist Lake' https://claude.ai/artifact/2TSudzUoEcLukQSarrHuSp (version 3, private to Brody; Petal design system snapshot as Petal Steps, bloom colours only — no v9). 14 boards: Main, Beat0, Beat5, Moonlight, Duet1–4, Arrival (4 frames), EchoBoard (3 frames), DistantIsles, DistantMini (extra: the 15-shape miniature in 4 states), Postcard, RoadOnward. Generator blake.py/bml.py on bcore.py (scratchpad; committed to the handoff at build). Board drawing 422 shapes at beat 9 before merging (Home 441). Open choices for Brody (art director's recommendation: keep): the jetty from the right rim with stone 9 at its land end + three pearl stepping stones (beat 6) to the pavilion; the pavilion back-right nearer the middle with lily rings of 6/8/10; the echo ripple in mist blue; the arrival's mist parts up/down. Waiting for Brody's one look.
- 2026-11-07 20:20 · brody · comment: Brody (2026-11-07, chat): 'approve the Mist Lake look' — the canvas 'Petal — Mist Lake' (version 3) approved, with the art director's four choices kept (jetty from the right with stone 9 + three pearl stepping stones at beat 6; pavilion back-right nearer the middle, lily rings 6/8/10; the echo ripple in mist blue; the arrival's mist parts top and bottom). The handoff goes into design/handoffs/<date>-mist-lake/ on this ticket's branch at build.
- 2026-11-07 20:29 · claude · branch: none → feat/ptl-181-mist-lake
- 2026-11-08 21:48 · claude · comment: **Implement pass (M1 round 7), on `feat/ptl-181-mist-lake` at c0f136c.**

  **Built:**
  - Mist Lake as the third place: the lily drawing, ported from the 2026-11-07 boards (`design/handoffs/2026-11-07-mist-lake/`, with renders and a README).
  - Nine beats in `audio/places/mist-lake.json`.
  - The hush and the echo.
  - The crossing and the arrival.
  - The postcard and the distant isle in the Home sky.
  - The Road onward for chapters 4–9.
  - No egg.

  **Gate (re-run by the orchestrator after the fixes):**
  - tk validate ✓, 203 issues
  - tools/tk 13 pass
  - web: 525 pass, 0 fail; typecheck clean; build 1256 KB
  - SudokuEngine 92 pass

  **Budget:** 362 shapes (Home is 441); 22 loops at beat 9 (Home is 26); no filters.

  **Screenshots Read** (WebKit, iPhone 15 Pro), all matching the boards:
  - beat 0
  - beat 5
  - beat 9 by day
  - moonlight
  - chapter 4 onward
  - Dev · Isle 4 onward
  - echo
  - wobble with echo
  - Home distant isle

  **Loudness (RMS after the limiter):**
  - Lake beat 0 is 2–5 dB under the Home Isle on all three tracks.
  - A Mist Lake board is within 0.4 dB of a Dawn Garden board.
  - The echo is 10–23 dB under her note.

  **Soak (local WebKit):**
  - L and IL stay flat (about 170 → 194 MB).
  - Board play grows in headless WebKit on staging too (about 1.4 GB in 5 min). That is outside this ticket; it's PTL-188 territory.

  **/code-review (high), 8 findings. All were real and all are fixed, with tests that fail before each fix:**
  1. The ambience bus got stuck at its old level after a swell. Home's bed stayed 11.5 dB too loud after a lake trip. (bc039e1)
  2. The echo filter stayed at the Rush brightness after a new board. (bc039e1)
  3. The echo-ring timer survived a board change. (69fcc39)
  4. The `.cell.echo` animation replaced her pop and the wobble. (6e9b0d7)
  5. The arrival swell did nothing at the lake. It is now relative to `ambBase`, and Dawn Garden and Petal Steps are unchanged. (bc039e1)
  6. A hidden world mapped taps to fake coordinates. (0055968)
  7. The Road onward ignored Dev · Isle preview. (0055968)
  8. Cleanup of `hushed`, `echoNote` and the woken count. (c0f136c)

  **As built (to fold into the plan at review):**
  - **Loudness floor.** This is a judgment call between "very soft" and "2–5 dB under".
    - On the Road the hush lifts the music and bed (never her cues) by 11.5 dB at beat 0, easing to 7 dB by beat 8.
    - Music Box Dreams is trimmed a further −2 dB at beat 0 and −5.5 dB after.
  - **Echo.**
    - It lands on an 8th, ¾–1¼ beat after her note, at 0.6 × (velocity × 0.45).
    - Low-pass 1.5 kHz (2.3 kHz in the Rush), reverb send 0.7, mirrored pan, no haptic.
    - The cell ring is driven by the board's timers.
  - **Road onward.** It uses a second `.path.onward` stone group. `worldState`, now pure in places.ts, returns `onward` and respects `preview`.
  - **WebKit tap mapping.** `toScreen` / `toIsle` now go through `isleFrame()`, built from the world's box, because WebKit's getScreenCTM ignores the camera transform. This also corrects zoomed-Road taps at Dawn Garden and Petal Steps.
  - **Retired / added.** `tint-mist-lake` is retired, and postcard gradients take an optional flat colour.
  - **Kept for PTL-202:** `recentDigits`, `lakeNow`, `waterTap` and `LILY_RINGS`.
  - **Interim arrival.** Until PTL-202, the arrival at Mist Lake is the Petal-Steps-style arrival.

  **Open for Brody's try:**
  - whether he's happy with the loudness floor
  - whether the echo ring is visible enough on his phone
- 2026-11-08 21:48 · claude · status: Ready for Development → In Progress
- 2026-11-08 22:53 · claude · status: In Progress → QA
- 2026-11-08 22:56 · claude · comment: QA gate (Brody 'happy' on the round-7 test link; rebased onto staging cec2676 — only a devlog conflict, both entries kept; code tree identical to the test link he tried): tracker valid · tk 13/13 · web 525/525 · typecheck · build 1256 KB (sw 3ii1k6wg) · engine 92/92. Screenshots re-read on the rebased build (WebKit iPhone 15 Pro): beat 0 pale under mist with stone 1 glowing; beat 5; beat 9 by day and in Moonlight with the Road onward into the misty sky; chapter 4 onward; the echo board (her 8, then the mist-blue ring ~670 ms later, Bm9); the distant isle in the Home sky; Mist Lake's postcard and the mist pearl in the scrapbook. No console errors. Listen check and soak: done in the implement pass and by Brody on the test link (unchanged code).
- 2026-11-08 22:56 · claude · status: QA → In Review
- 2026-11-08 22:57 · claude · comment: branch-review · feat/ptl-181-mist-lake @ 03d1d13 · no findings
  Read: web/src/audio (engine.ts hush/echo/ambBase, instruments.ts lakeBed, soundscape.ts), places.ts (worldState/onward/isleFrame), restore.ts, ui/world.ts, ui/home.ts (worlds map, touchWater, distant isles, crossing on from a place), ui/play.ts, ui/postcard.ts, ui/roadArt.ts, ui/canvas.ts ripple. Skipped as non-logic: the handoff renders, ui/mistLake.ts drawing (checked in screenshots and the budget test), styles.css, docs, tests (green in the gate).
  Checked: echoes are cleared on a new board, a track change, leaving the board and at the finale; the echo is the same for a right or a wrong digit; isleFrame's 393×560 frame matches every world's viewBox.
  Vibe check: chill · relaxing · fun — the lake is hushed but never silent, her notes answered softly in key; no drums, no failure, wonder as it wakes.
- 2026-11-08 22:57 · claude · status: In Review → Ready to Merge
- 2026-11-08 22:57 · claude · comment: Merged to staging as d571bf8 (Brody 'happy' on the round-7 test link — his try on the test link is the playtest, Brody standing in, as for PTL-195). Reaches her with PTL-202 in one release.
- 2026-11-08 22:57 · claude · status: Ready to Merge → Done
