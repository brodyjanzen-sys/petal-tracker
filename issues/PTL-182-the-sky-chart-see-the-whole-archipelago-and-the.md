---
id: PTL-182
title: "The Sky Chart: see the whole archipelago and the Road"
status: Done
priority: medium
project: web
milestone: M1 First Bloom
labels: [ui, delight, design, playtest]
assignee: ios-engineer
estimate: 5
parent: null
blocked_by: [PTL-180, PTL-181]
branch: feat/ptl-182-sky-chart
created: 2026-11-02
updated: 2026-11-12
---

## User story

As Player One, I want to rise above the clouds and see the whole sky of floating isles and the Road I've travelled, and drop in to visit the places I've woken, so I feel how far I've come and wonder what's ahead.

## Acceptance criteria

- [x] The Sky Chart per world-bible §4, drawn in **Blossom Isles**. She opens it by pinching the world closed, by tapping the compass rose (first in the top row), or by tapping the far isle above the Gate. The camera rises over the whole archipelago:
  - every isle is a flower, and the Road of golden seed-stones winds from Dawn Garden to the top, open all the way;
  - places she has woken are in colour; hers is as awake as she has made it, with Petal there; places ahead are closed buds asleep in the clouds.
- [x] Tap a woken isle to glide there and admire it:
  - Dawn Garden → the whole Home Isle;
  - hers → her stone on the Road (PTL-195's first-visit arrival plays there if she hasn't seen it yet);
  - a place she has passed → a **visit**: its world fully restored, the stones sing, no puzzle; Back rises to the chart again;
  - a place not drawn yet → its name rises on the chart.

  From the chart, Back (the back pebble, Android back, Escape, spreading two fingers) returns to the Isle.
- [x] Places ahead keep their secrets: no names on screen or for VoiceOver, and no hints of what they hold. Tapping a bud only makes it sway and chime.
- [x] The chart reads the Journey and `ROADS`: a place shows as itself once it's drawn; chapters without art show a simple blossom in their colours.
- [x] Reduce Motion: the rise, the descents and Petal's hops are cross-fades. Moonlight: the night chart.
- [x] Light on her iPhone: built on first open, `display:none` when closed, no filters, inside the shape and loop budget. No badges, counts or new on-screen words (one card in How Petal works).

## QA test points

- Screenshots read against the Sky Chart boards: chapter 1, mid-chapter 2 and after chapter 3 (Dev · Chart), Moonlight, the rise there and back, a visit to Petal Steps, a bud tapped, Reduce Motion.
- The VoiceOver tree names no place ahead.
- WebKit soak (variant K); no console errors.
- Vibe: chill · fun · wonder

## Plan

### Approach
The Sky Chart is the world map. She pinches the world closed and the camera rises above the clouds, and she sees the whole sky at once:
- every isle is a flower on its stem;
- the Road of golden seed-stones winds up from Dawn Garden to the Road's end at the top;
- the places she has woken are in colour, the place she's on is as awake as she has made it, with Petal hovering there;
- the places ahead are closed buds asleep in the clouds.

She taps a woken isle and Petal flies over, then the camera comes down into it so she can look around. Nothing on the chart counts, scores or asks for anything. It's a place to look, the way you'd step outside to look at the stars.

**What changed since the first acceptance (2026-11-02):**
- **"Open it all"** (2026-11-02): the whole Road is open on the web, so the chart has no cloud wall and nothing on it looks locked.
- **No illusions** (2026-11-04): the rise is an ordinary camera move up and out.
- **Blossom Isles** (2026-11-05): the chart is drawn in the new look, with PTL-197's toolkit and bloom colours. The v0 Sky Chart board (isometric blocks, with the cloud wall) is superseded.
- **Built on what's there now (2026-11-07):** PTL-180 (Petal Steps, merged) gives the per-place Road (`ROADS`), Petal Steps' world and its far-off miniature (`petalStepsMini()`). PTL-195 (the arrival and the Chime Tree, built, merging with the big release) decides when a first-visit arrival plays. PTL-201 rewinds her Road to Petal Steps' first stone at that release, so when the chart reaches her she'll be somewhere on Petal Steps or Mist Lake.

**1. How she opens it**
- **Pinch the world closed**, anywhere in the world: on the whole Home Isle, on the Road, or during a visit.
  - Two fingers closing by about a quarter starts the rise, which then plays out by itself. The camera doesn't follow her fingers, so it's never fiddly and there's no work every frame.
  - One finger never triggers it, and neither do three. The tap that follows a pinch is swallowed, so a pinch can't also open a place or swirl the sky by accident.
  - It doesn't work in a close-up (the Sunlit Spot, the Teahouse), on a sheet, on a board, during the tutorial, or while a moment plays (`busy`, or PTL-195's `moment`).
  - The world area gets `touch-action: none` and WebKit's `gesturestart` is blocked, so a stray pinch can't zoom the whole app (it can today: the page only has `touch-action: manipulation`).
- **The compass rose:** a small eight-petal rose in plum ink, in the icons' line style (`icon('compass')` in `ui/dom.ts`).
  - It goes first in the top row's icons (`.hometop .right`), before the Garden, the music box and Settings, from day one.
  - No dot, badge or count. An ordinary icon, like its neighbours.
- **The far isle as a door.** From chapter 2 the Home Isle shows Petal Steps far off above the Gate (PTL-180's `distant()`, at about (252, 64)). PTL-180 left it "not tappable until PTL-182"; tapping it now rises to the chart. When PTL-181 floats Mist Lake out there too, it's a door the same way.
  - So the chart has a place in the world (world-bible §4: every feature is a place).
  - The door is a tap area of its own, by position (`FAR_ISLE` in `places.ts`), and it exists only while a far isle is drawn. It isn't added to `PLACES`, so Dawn Garden's drawing stays byte-identical to PTL-197's (`web/test/fixtures/`).
  - It's a pointer shortcut. For VoiceOver the compass rose is the way in, and the far isle stays `aria-hidden`.
- **Teaching uses words; play doesn't.** There's no pop-up tip. "How Petal works" gains a seventeenth card, "Can I see the whole sky?":
  - "Pinch the Isle, or tap the compass rose, to rise above the clouds."
  - "Places you've woken are in colour. The buds are places still asleep — they bloom when you get there."
  - The card names no place.

**2. The rise: what the camera does**
- **One move, one element.** Today `focus()` resets the camera (`.cam`) to rest before each move, so a rise built on it would jump when it starts from the Road view. Instead the rise moves a new wrapper round the camera. The camera keeps whatever framing it has (the Home Isle at rest, the Road view, a visit) and the wrapper carries it:
  - The world on screen shrinks smoothly into its own slot on the chart, about 1.4 s, eased by CSS. It's measured once at the start, with no work every frame.
  - The chart layer opens around it (scale 1.8 → 1, transparent → visible).
  - The two meet exactly. A drawing shrinks into the slot of the place it *is*: the Home Isle (and the Road's fallback path, which is Dawn Garden's) into Dawn Garden; Petal Steps into Petal Steps. So it feels like rising, not like changing screens.
  - The wisps drift past as it settles. The music softens for a moment (`music.hush`), Petal plays its rising "look!" pair (`music.petalVoice('up')`), and there's a soft haptic.
- **Once settled, the world is `display:none`**, so its loops (the stones' halos, Petal's bob, the Heart Bloom, Petal Steps' doves) stop costing anything. Only the chart is drawn.
  - For about a second both layers are on screen. That's the same shape as PTL-180's crossing, under the same mist.
  - The sound stays the place's she rose from: no bed swap on the chart. Landing somewhere else swaps the bed the way the crossing does (`soundSync()`).
- **Coming down** reverses it. The chart grows around the isle she tapped and fades, and that place's world grows out of its slot to the right view:
  - **Dawn Garden** → the whole Home Isle.
  - **The place she's on** → her stone on the Road, through **the road button's own door** (`enterJourney()`). PTL-195's check comes first, unchanged: if her place's arrival is still to come (after Dawn Garden's finale, or after PTL-201's rewind), the chart fades into the arrival's road of sky instead of the descent. Otherwise the chart's descent replaces the Gate crossing, and then the stones sing up to hers as they do now (`walkIn`).
  - **A place she's passed** → a visit (part 5).
- **Reduce Motion:** every rise and descent is a 0.6 s cross-fade. Petal appears where it's going instead of flying, and the buds don't sway.
- **How she gets back from the chart:**
  - the back pebble at the top left (the Road's and the close-ups' Blossom pebble, `#jBack` / `.vback` style);
  - Android's back (one more step in the existing `pushBack` / `onPop` handling);
  - Escape;
  - spreading two fingers;
  - tapping Dawn Garden.

  All of them land on the whole Home Isle (home is home). The top row and the dock fade away while she's up in the sky and come back when she lands.

**3. What the chart looks like (drawn cheaply)**

**One frame, no scrolling.** All nine places fit one portrait frame (393×852, the boards' phone size), scaled to fit the screen. On every iPhone that's nearly exact, because they share one shape. The sky behind it is the page's own Blossom sky and the sky canvas (`SKY`), as on the Isle.

Home is at the bottom, nearest and biggest. The Road zig-zags upward, and each place further on is a little smaller, paler and hazier, like a soft horizon. Rough slots (the design pass sets the final numbers):

| # | Place | Slot (chart units) | About this wide |
|---|---|---|---|
| 1 | Dawn Garden | (196, 700) | 150 |
| 2 | Petal Steps | (300, 560), up and right, matching the far isle seen from home | 105 |
| 3 | Mist Lake | (100, 470) | 95 |
| 4–8 | (asleep until she arrives) | zig-zagging up, (290, 380) → (270, 150) | 80 → 50 |
| 9 | the Road's end | (196, 105), below the back pebble | 64 |

**Not every isle is drawn in full.** Each one is a **miniature**: tens of shapes, not hundreds.
- **Dawn Garden: new here,** about 25 shapes from PTL-197's toolkit (`ui/blossom.ts`, `ui/paint.ts`):
  - the five-petal blossom isle on its cloud;
  - the golden heart;
  - the tulip-dome tower;
  - the flower-arch Gate;
  - a dot of the Heart Bloom.
- **Petal Steps:** PTL-180's `petalStepsMini()`, the same miniature she sees from home. Two small as-built changes, with Home's output unchanged (a test checks it):
  - it takes its placement (today it's fixed at the Home sky spot);
  - it takes its gradient prefix. Today it borrows Dawn Garden's mist and cloud gradients (`#wMist`, `#wp-cloud`), and those can't be relied on while Dawn Garden's world is `display:none`. The chart carries its own copies.
- **Mist Lake:** PTL-181's `mistLakeMini()` (its draft plan has one), with the same two options.
- **A place with no drawing yet** (chapters 4–9, until the native app at Christmas): a simple open five-petal blossom in that place's colours, from the postcard `tint-<place>` palettes PTL-183 and PTL-197 already have (`styles.css`).
- **A place ahead:** a closed flower bud on a curl of stem, sepals wrapped, pearly-lilac, half in cloud.
  - It's the same bud for every place: no names, no hints, and no art committed before a place is designed.
  - The last bud, at the very top, is a little larger with a faint gold glow: the Road's end, with no hint of what's there.
  - A bud's slot carries no place id or tint class. When she reaches a place, its slot's markup is swapped once for the place's own (a miniature or a blossom).

**The isles wake with her.** Each chart isle is a group with the far isle's awake classes (`m1`…`m9`, shapes tagged `data-mg`, the pale-twin rule in `styles.css` already covers them). Classes switch only when they change, as PTL-180's far isle does.
- The place she's on looks exactly as awake as she has made it.
- Every place she's passed is in full colour.
- At night their tiny lanterns are lit (`bloom-window`, like the far isle's `.dlamp`).
- The far isle's `.world .dist` rules (mist, umbrella, lanterns) get a twin scoped to the chart.

**The Road** is a trail of golden seed-stones: one dotted path for the stretch she's walked, with a soft wider glow under it, and one fainter pearl path ahead into the clouds. As the chart settles, the walked stretch brightens once from home up to her isle, gap by gap: a one-off fade with nothing per frame. "Look how far you've come."

**Petal** is a tiny copy of the guide drawing hovering over her isle. It flies with world.ts' `flyFirefly`, which flies whatever Petal an SVG holds. The world's Petal is hidden with the world, so only one is ever on screen. After 23:00 it's the sleepy Petal.

**Clouds and mist** are PTL-197's puff clouds and radial-gradient mist puffs: no blur, no filters. The mist sits thicker over the buds than over the woken isles.

**Moonlight:** the night chart sits on the indigo Blossom sky with its moon. The sky canvas draws the stars, the buds glow faintly pearl and the Road's seeds glow gold.

**The budget (PTL-188 rules):**
- The chart is built the first time she opens it and kept. Later opens only switch classes, and only when something changed. It's `display:none` whenever it's closed.
- No filters, no blur and no hex colours: every colour is a bloom token.
- No custom properties written per frame. The pinch reads finger positions and writes nothing until it decides.
- At its richest (all nine woken, at night) it stays at **≤ 200 painted shapes**. The Home Isle has 441, plus 24 for the far isle. It has **≤ 4 looping animations**:
  - Petal's bob;
  - the current isle's soft glow;
  - the buds' slow breath, as one group;
  - the Moonlight lanterns' twinkle, as one group.

**4. Tapping on the chart**

| She taps | What happens |
|---|---|
| **Dawn Garden** | Petal flies there; the camera comes down to the whole Home Isle. This holds in chapter 1 too, when it's also hers: home is home, and the road button is right there |
| **The place she's on** | Petal flies there; the camera comes down to her stone on the Road, through the road button's door. The stones sing as they do now. PTL-195's arrival plays instead if she hasn't seen it |
| **A place she has passed, that is drawn** | Petal flies there; the camera comes down into it for a **visit** (part 5). Today that's Petal Steps; Mist Lake too once PTL-181 lands |
| **A place she has passed with no drawing yet** | Petal flies there and does its little loop. The place's name rises in Fraunces italic for about 2 s, with a soft chime. It's admired on the chart, because there's no world to enter yet |
| **A sleeping bud** | The bud sways, a soft in-key note answers (`music.sparkle`, the sky-touch note), and Petal glances at it. No name, no "locked", no dead end: just wonder |
| **Open sky** | Petals swirl, as on the Isle today |

- **Names are never printed on the chart.** A place's name rises only when she taps a passed place that isn't drawn yet. The screen reads with zero words (brief §3).
- **"Reached"** means her Journey has moved on to it: its chapter ≤ hers. That happens at the previous place's ninth stone. Its name first shows in its arrival (PTL-195) or, for a place not drawn yet, in the finale's name reveal. On the chart, a place whose arrival is still to come is hers, drawn as awake as she's made it, and tapping it plays the arrival. The chart never shows its name first.
- **VoiceOver:**
  - reached isles are buttons with their names, "home" on Dawn Garden and "you're here" on hers;
  - the buds are one quiet group, "More of the Road, still asleep". No names and no count;
  - nothing in the chart's markup names a place ahead: no labels, ids, classes or tint classes (tested).

**5. Visiting a place she has passed**
- When she taps a passed place that's drawn, she's set down in its own world (PTL-180's, from `ROADS`), framed as its Road view:
  - every stone gold, at full colour;
  - Petal at its resting spot (`restPerch` already gives the ninth stone: the Chime Tree's foot at Petal Steps);
  - its own sound bed (rain on leaves at Petal Steps);
  - its name as the title;
  - **no stone-to-play button**, because there's no puzzle here.
- Tapping any stone makes the path sing up to it (`music.stones`), just for fun.
- Back, or a pinch, rises to the chart again.
- **No new world mode is needed.** A place she's passed already draws all nine beats awake and every stone done (`worldState`). The visit shows that world with `showWorld()` and `applyWorld()` and adds a `visit` mode to Home: the Road's look and back pebble, without the play button, with any stone tappable. PTL-180's "one world at a time" rule holds.
  - While a Dev · Chart preview is on, the visit applies the place as if just passed (`applyWorld(el, w, chapter + 1, 0)`). `refresh()` puts her real state back as she leaves.
- Her track doesn't change. PTL-195's once-only Lavender Rain switch belongs to arrivals, not visits.

**6. What it reads (so isles appear as they're drawn)**
- **`chart.ts` (new, pure, no page access)** turns her Journey into the chart's state. For each of the nine places in Road order (`ROAD_PLACES`):
  - is it home, passed, hers now, or asleep;
  - how many beats are awake (`restoredBeats`);
  - whether it can be named;
  - whether it's drawn;
  - where a tap leads: home · road · visit · admire · wonder.
- **"Drawn"** means the place has an entry in `ROADS` (a `WorldId`) and a miniature in the chart's small registry. When Mist Lake, and later any place, gets both, it appears on the chart as itself with no chart change.
- **Past the last place** (chapter 9 or later in code), all nine are woken and Petal is at the top.
- **Nothing is saved.** The chart only reads her progress, so it can't lose anything.
  - While the chart or a visit is open, `atRest()` is false, so an update waits for her to land, as it does in a close-up (PTL-189).
  - If iOS restarts the page, she resumes on the Home Isle: the resume record only puts her back on the Road for `data-mode="journey"`, and the chart and visits have modes of their own.

**7. Sound and touch**
- Only existing calls, all in key:
  - `music.hush`, and `music.petalVoice('up')` on the rise;
  - `music.petal` for Petal's hop;
  - `music.sparkle` for a bud;
  - `music.stones` for a stone's song on a visit;
  - the place's bed on landing (`music.setBed`, PTL-180).
- Haptics go through `haptic()` (`haptics.ts`).
- No new sounds, so no sound-design work. Brody listens on the try-it.

**Out of scope**
- Drawing chapters 4–9 (native, Christmas). Until then they're simple blossoms on the chart.
- Secrets on the chart. Petal Steps' night stone (S6) and what waits at the Road's end stay native, by key only.
- Free panning or zooming around the chart (one frame fits the phone).
- New sounds or Petal lines.
- Postcards from the chart.
- Settling the Road's order (a contradiction between docs, for its own ticket).

**Order of work**
1. The design pass, then Brody's one look.
2. `chart.ts` and the `CHART` layout, with their tests.
3. The drawing (buds, blossoms, Dawn Garden's miniature, the minis' options, the Road, the mist, tiny Petal) and the budget and no-spoiler tests.
4. The rise and descent, the overlay and the ways back, the compass rose, the far-isle door, the pinch.
5. Visits.
6. The Dev row, QA hooks, the guide card and strings.
7. Screenshots, the VoiceOver tree, the soak and the docs.

### Files / areas
- **`web/src/chart.ts` (new, pure):**
  - `chartState(journey, drawn)`: per place its state, beats, named or not, drawn or not, and where a tap leads;
  - `chartPlace` lookups.
- **`web/src/places.ts`:**
  - `CHART`: nine slots in Road order (centre, size, depth) and the Road's waypoints between them;
  - `FAR_ISLE`: the far isle's tap area. `nearestPlace` gains a "far isle shown" flag and can answer `'sky'`, only while a far isle is drawn. `PLACES` and `PlaceId` are unchanged.
- **`web/src/ui/skyChart.ts` (new; its markup is pure, like `petalSteps.ts`):**
  - `chartSvg()`: its own defs (mist, cloud), clouds, mist puffs, the Road (walked, glow, ahead), nine isle slots, tiny Petal;
  - `applyChart()`: awake classes, the walked Road and a slot's bud → place swap, only when they change;
  - the bud, the simple blossom and `dawnGardenMini()`;
  - the miniature registry: `petal-steps` → `petalStepsMini()`, `mist-lake` → PTL-181's `mistLakeMini()`;
  - built on first open, `display:none` when closed.
- **`web/src/ui/petalSteps.ts`:** `petalStepsMini()` takes optional placement and gradient prefix; with no options, Home's markup is unchanged.
- **`web/src/ui/pinch.ts` (new):** a small pure reducer (two pointers → `rise` / `descend` / nothing, plus swallowing the next click) and its listener.
- **`web/src/ui/home.ts`:**
  - `chart` and `visit` modes, joining `home`, `journey` and `place` (`setMode`, `inert`, `data-mode`);
  - `riseToChart()` and `descendTo(place)`, and the wrapper round the camera that carries the rise;
  - the compass rose in the top row; the chart's overlay with the back pebble;
  - Android back (`pushBack('chart' | 'visit')`, `onPop`) and Escape;
  - `atRest()` false on the chart and on a visit;
  - the far-isle door in `placeUnder` / `onWorldClick`;
  - the descent to the Road through `enterJourney()`: PTL-195's `welcomeDue` → `welcome()` first, else the chart's descent in place of `cross()`, then `walkIn`;
  - a visit: `showWorld` + `applyWorld`, `soundWorld()` following the visited place, any stone singing;
  - the rise refuses while `busy`, while a moment plays (`moment`), in a close-up, on a sheet or a board.
- **`web/src/ui/dom.ts`:** the `compass` icon (an eight-petal rose).
- **`web/src/ui/guide.ts`:** `guideArt('chart')`: a bud, a blossom and a little seed-stone road.
- **`web/src/strings.ts`:**
  - the compass rose's label;
  - "More of the Road, still asleep";
  - the "home" and "you're here" suffixes;
  - the visit's back label ("Back to the sky");
  - the guide card;
  - `S.dev.chart`.
  - No new on-screen words outside the guide card.
- **`web/src/ui/sheets.ts`:** a **Dev · Chart** row (`?dev` only) with presets 1 · 2½ · 4 · all · live. In code they are (0, 4), (1, 4), (3, 0) and (9, 0) (chapter, stones solved): Dawn Garden half awake; Petal Steps half awake; three isles woken with Cloud Library hers; everything woken. They never touch the save.
- **`web/src/main.ts`:** `__petal.chart(preview?)`, `__petal.descend(id)`.
- **`web/src/styles.css`:**
  - the chart layer and its isles (the far isle's rules twinned for the chart);
  - buds, the Road, the rise and descent transitions;
  - `#home[data-mode="chart"]` hiding the top row and dock; `#home[data-mode="visit"]` sharing the Road's world look, without the play button, every stone tappable;
  - the Moonlight lanterns;
  - `touch-action: none` on the world;
  - the Reduce Motion list.
- **`web/scripts/soak.ts`:** variant **K** (below; A–I, M and R are taken).
- **Tests:**
  - `web/test/chart.test.ts` (new);
  - `web/test/skyChart.test.ts` (new: budget and no spoilers, read with `web/test/svgwalk.ts`);
  - `web/test/pinch.test.ts` (new);
  - `web/test/places.test.ts` (the far-isle door);
  - `web/test/petalSteps.test.ts` (the mini's default output unchanged).
- **Docs and design:**
  - `design/handoffs/<date>-sky-chart/`;
  - `docs/game-design/world-bible.md` (the §4 row in buds instead of "misty", plus a "Sky Chart, as built" note);
  - `design/brief.md` §5 (the compass rose icon);
  - `docs/devlog.md`;
  - the "not tappable until PTL-182" comments in `petalSteps.ts` and `styles.css`.

### Design source
**A Claude Design pass first.** This is a new screen whose whole job is its composition: nine isles in one phone frame. Every world screen so far had approved boards before the build.
- The canvas is "Petal — Sky Chart", on the Petal design system (bloom tokens). The art director draws it with PTL-197's generator core (`design/handoffs/2026-11-05-blossom-isles/generator/bcore.py`), so the miniatures match what's built.
- The design pass starts now that the plan is approved. Brody approves the boards with one look before the build. They're committed to `design/handoffs/<date>-sky-chart/` with a README, `canvas.json` and PNG renders.

| Board | Shows |
|---|---|
| `Chart1` | Chapter 1, mid-way, dawn: Dawn Garden half awake, eight buds asleep, tiny Petal at home |
| `Chart2` | Mid-chapter 2: Dawn Garden in colour, Petal Steps half awake, the Road lit to it |
| `Chart4` | After chapter 3: three isles in colour, Cloud Library as a simple blossom with Petal there, five buds |
| `ChartMoon` | `Chart2` at night |
| `Rise` | Three frames: the Home Isle shrinking into its slot as the sky opens |
| `Parts` | The compass rose in the top row (both themes); a bud, and a bud swaying; the simple blossom; the three miniatures side by side; a name rising on tap |

- **A visit** needs no board: it's PTL-180's `Main` board (`design/handoffs/2026-11-05-petal-steps/Main.dc.html`, Petal Steps restored) without the play button.
- **The v0 `Main.dc.html`** (`design/handoffs/2026-11-02-petal-world-v0/`, isometric, with the cloud wall) is superseded. Only its composition carries over: home at the bottom, the Road climbing to the top.
- **Keep the boards away from Player One.** They show Mist Lake restored.

### Non-code steps
- **Brody:** give the Sky Chart boards one look.
- **Try it** on the test link with `?dev`:
  - Settings → **Dev · Chart** 1 · 2½ · 4 · all (your save doesn't change). For each one:
    - pinch the Isle closed;
    - tap the compass rose;
    - tap every isle and a bud;
    - try the back pebble and Android back;
    - pinch the Road closed too.
  - On preset 4, tap Petal Steps for a visit and tap its stones.
  - Try it at night (Settings → Theme → Moonlight).
  - His Android is fine for the pinch; an iPhone too if he can borrow one, with Reduce Motion on (Settings → Accessibility → Motion).
- **Player One** feels it after the next "release" (`playtest`). It isn't a secret.

### Branch
`feat/ptl-182-sky-chart`, from `staging` once PTL-181 (Mist Lake, the place) has merged, and squash-merged back. PTL-180 is merged. PTL-195 is expected on `staging` by then (it's in the big release).

### QA
- **Unit tests (`bun test`):**
  - **`chartState`** (chapter, stones solved, 0-based as in code):
    - (0, 0): Dawn Garden is home and hers at 0 beats; eight asleep; only Dawn Garden named.
    - (1, 4): Dawn Garden passed at 9; Petal Steps hers at 4; seven asleep.
    - (3, 0): three passed; Cloud Library hers, not drawn; five asleep.
    - (9, 0) and (50, 8): all nine woken, no errors.
  - **No spoilers, at every one of the 81 Journey positions:**
    - the names that can be shown are exactly the places with chapter ≤ hers;
    - the chart markup contains **no name or id of a place ahead** anywhere: text, aria, classes (tint classes included), ids or data attributes.
  - **Taps:**
    - Dawn Garden → home, in every chapter;
    - hers → the Road;
    - passed and drawn → a visit; passed and not drawn → admired;
    - asleep → wonder, and it never navigates.
  - **Drawn comes from `ROADS`:** a test `ROADS` with one more place makes it appear as itself.
  - **Layout:**
    - nine slots in Road order inside the frame;
    - tap areas ≥ 44 pt and none overlapping, at 375×812 and 430×932;
    - the Road passes every slot in order;
    - Dawn Garden's slot is where the rise lands;
    - Petal Steps is up and to the right of it, matching the far isle from home.
  - **The pinch reducer:**
    - closing by ≥ 25% → one `rise`; spreading by ≥ 33% on the chart → `descend`;
    - one finger never triggers it, and neither does a three-finger touch;
    - the click after a pinch is swallowed;
    - it does nothing in a close-up, a sheet or a moment.
  - **Visits:** a passed drawn place shows 9 beats, every stone done, no current stone and no play button.
  - **The far-isle door:** it only answers while a far isle is drawn. The Gate's and the music box's tap areas are unchanged.
  - **The mini:** `petalStepsMini()` with no options is byte-identical to today's; Home's markup snapshot is unchanged.
  - **Budget:**
    - the chart at its richest (all nine woken, at night) has no `<filter`, no `filter:`, no blur and no hex;
    - painted shapes ≤ 200 and looping elements ≤ 4.
  - **Strings:** the new strings are in `strings.ts`, and the guide card names no place.
- **Gate:** `scripts/tk validate`, tk tests, web `bun test`, `bun run typecheck`, `bun run build`, engine tests. `check-calm.sh` doesn't exist yet (PTL-7), so the calm read is by hand: no badges, counts or new on-screen words, and every movement has a Reduce Motion path.
- **Screenshots.** Playwright WebKit with the iPhone 15 Pro profile (393×852, laid over each board), plus Chrome at 375×812 and 430×932. Each one opened and compared with its board:
  - Dev · Chart 1 ↔ `Chart1`; 2½ ↔ `Chart2`; 4 ↔ `Chart4`; all woken; 2½ at night ↔ `ChartMoon`.
  - The rise: three frames from home and one from the Road ↔ `Rise`.
  - Coming down to home, to the Road at Petal Steps, and a visit to Petal Steps (preset 4): three frames each.
  - Coming down to hers when her arrival is still to come: the chart fades into PTL-195's arrival.
  - The Reduce Motion cross-fades.
  - A bud swaying with no name on screen; a passed undrawn place's name rising (chapter 6).
  - Home with the compass rose in both themes ↔ `Parts`; the far isle tapped.
  - The guide card.
  - No console errors.
- **VoiceOver:** at (1, 4), Playwright's accessibility snapshot has buttons for Dawn Garden and Petal Steps only, the buds as one nameless group, and nothing named ahead.
- **WebKit soak** (`web/scripts/soak.ts`, iPhone 15 Pro profile), **variant K**, side by side with staging's D and G:
  - 20 rises and descents (home, the Road, a Petal Steps visit), then 2 minutes idling on the chart at night with all nine woken.
  - **Pass:**
    - memory levels off like D and G;
    - the page's element count returns to where it started (the chart is built once, not per open);
    - idle CPU on the chart is no higher than idle on the Isle;
    - live sounds stay bounded.
- **Playtest** (`playtest` label): Brody on the test link, then Player One after the release. "Did rising into the sky feel like seeing your whole journey? Was pinching easy, and did it ever happen by accident?"

### Vibe check
- **Girly:** a sky of flowers, buds waiting to bloom, a Road of golden seeds, little lanterns at night.
- **Chill:** a slow rise into open sky, no words, nothing to do up there.
- **Relaxing:** it only shows what she has already done and that the rest is waiting. It never asks anything.
- **Fun:** pinch the Isle and float up; tap a bud and it sways and sings; tap Petal Steps and drop in for a visit.
- **Calm risks:**
  - **A map can read as a to-do list** ("look how much is left"). No counts, percentages or ticks. The places ahead are buds, not padlocks, and the far ones fade into a soft horizon so the end never looms.
  - **No spoilers:** no names or hints of places ahead, on screen or for VoiceOver. A test checks it at every Journey position. The chart never pre-empts a place's arrival.
  - **No new badges:** the compass rose is a plain icon.
  - **No accidental rises:** two fingers and a clear pinch only.
  - **Reduce Motion:** cross-fades everywhere.

### Estimate
**5.**
- The chart, its miniatures, the rise and descent, the pinch, the compass rose, the tests and the soak are about 3–4 on their own.
- Visits add a `visit` mode on PTL-180's worlds.
- The design pass is the art director's, before the build.

### Dependencies
- **Blocked by PTL-180** (done: `ROADS`, the per-place worlds, `petalStepsMini()` and the far isle).
- **Blocked by PTL-181, Mist Lake the place.** The chart lands with three real isles, and Mist Lake's miniature comes from its own art.
  - The chart needs the place (its `ROADS` entry, its art and `mistLakeMini()`), not its arrival. So it doesn't wait for the new "Arriving at Mist Lake & the Duet" ticket.
  - PTL-181 should give `mistLakeMini()` the same placement and gradient-prefix options as `petalStepsMini()`. If it doesn't, this ticket adds them.
- **PTL-195** isn't a blocker. The descent to the Road goes through the road button's door, so whatever PTL-195's arrival check is when this branches, it applies. It's expected on `staging` first, with the big release.
- **PTL-201** needs nothing from here. After its rewind she's at Petal Steps' first stone with its arrival due, which the chart respects (above).
- **It can release on its own.** It has no once-only ceremony.

### Decisions (Brody, 2026-11-07: "approved" — the recommended answers)
- **How she opens it:** pinch the world closed, *and* a compass rose first in the top row (there from day one, no dot or badge), *and* the far isle above the Gate becomes a door to the chart.
- **The places ahead:** all of them to the top, as the same closed bud asleep in the clouds, smaller and fainter the farther they are, the last with a faint gold glow. Each blooms on the chart when she arrives.
- **Visits** to a place she has passed are in this ticket (estimate 5): the camera comes down into it fully restored, the stones sing, no puzzle.
- **Also blocked by PTL-181** (Mist Lake, the place); the chart needs its art and miniature, not its arrival.
- **Design pass first** ("Petal — Sky Chart"); Brody approves the boards with one look before the build.
- Labels: add `design` and `playtest`.

## Activity

- 2026-11-02 21:48 · game-designer · created in Backlog
- 2026-11-02 21:48 · game-designer · blocked_by: +PTL-180
- 2026-11-02 21:48 · game-designer · comment: From the world bible (docs/game-design/world-bible.md), written after Brody: 'i really want this to feel like a journey, a magical world.'
- 2026-11-07 17:43 · brody · comment: Brody (2026-11-07, chat): 'approved' — the draft plan's recommended answers: open it by pinch + a compass rose first in the top row (no dot/badge) + Petal Steps far off above the Gate as a door; places ahead are identical closed buds; visits to passed places in this ticket (estimate 5); also blocked by PTL-181. Plan to be refreshed against PTL-180/195 as built before writing.
- 2026-11-07 17:53 · claude · plan written
- 2026-11-07 17:53 · claude · labels: +design +playtest
- 2026-11-07 17:53 · claude · estimate: 3 → 5
- 2026-11-07 17:53 · claude · blocked_by: +PTL-181
- 2026-11-07 17:53 · claude · status: Backlog → Awaiting Approval
- 2026-11-07 17:53 · claude · comment: Plan written: the 2026-11-05 draft refreshed against PTL-180 as built (and PTL-195's branch); description replaced with the approved acceptance. No change of substance. Two gaps filled: Mist Lake's far isle (from PTL-181) is a door to the chart too; tapping Dawn Garden on the chart lands on the whole Home Isle. Estimate 5 (visits), labels +design +playtest, blocked by PTL-181 (the place, not its arrival).
- 2026-11-07 17:53 · brody · comment: Plan approved in chat (2026-11-07: 'approved') with the recommended answers; refreshed without change of substance.
- 2026-11-07 17:53 · brody · status: Awaiting Approval → Ready for Development
- 2026-11-09 01:18 · claude · comment: Design pass (M1 round 8, per the approved plan): Claude Design canvas 'Petal — Sky Chart' https://claude.ai/artifact/3cvbYn1vmypojGA5k5ktB4 (version 3, private to Brody; Petal design system, bloom- colours only, no new tokens). Boards: Chart1, Chart2, Chart4, ChartMoon, Main (extra: the canvas's entry, = the Dev 'all' preset), Rise (3 frames), Parts. Busiest 149 shapes (plan ≤ 200; Home 441), no filters. Bundle + generator (bchart.py on bcore.py/bisle.py, minis.ts dumps the built petalStepsMini/mistLakeMini) in the session scratchpad until Brody's look; committed to design/handoffs/<date>-sky-chart/ at build. Open choices (art director recommends keep): the compass rose (four-point rose, four small petals, a seed heart); a place just reached drawn truthfully pale; the simple blossom wakes heart 1 / meadow 4 / petals 7; buds a size below their slot and fading with height; the sun where Home has it; keep the extra Main board. Build note: mistLakeMini() needs a chart option to drop its three home-only onward stones. Waiting for Brody's one look.
- 2026-11-09 07:55 · brody · comment: Brody (2026-11-09, chat): 'approve the Sky Chart look' — the canvas 'Petal — Sky Chart' (version 3) approved, with the art director's six choices kept (the compass rose; a place just reached drawn truthfully pale; the simple blossom waking heart 1 / meadow 4 / petals 7; buds a size below their slot and fading with height; the sun where Home has it; the extra Main board). The handoff goes into design/handoffs/<date>-sky-chart/ on this ticket's branch at build.
- 2026-11-12 20:04 · claude · branch: none → feat/ptl-182-sky-chart
- 2026-11-12 22:15 · claude · comment: Implement pass (M1 round 9) on feat/ptl-182-sky-chart off staging e1d1e82 (PTL-202 merged). Built by the iOS engineer in a worktree; review, fixes and checks by the orchestrator.
  Commits: d7798cc the handoff (design/handoffs/2026-11-09-sky-chart/) · 2cb1e7d the chart's state and drawing (chart.ts, skyChart.ts) · b878ee4 the rise and descents, visits, compass rose, far-isle doors, pinch · e97c64c back pebble fade, rising name in the gutter, focus ring; soak variant K · f2c35a5 docs as built · 5393e27 + 5b88dae + e68b672 code-review fixes.
  Gate: web 619/619 (staging 561) · typecheck · build 1306 KB · tk 13/13 · tracker valid · engine 92/92.
  Screenshots read (WebKit iPhone 15 Pro; Chrome 375×812 and 430×932): Dev · Chart 1/2½/4/all ↔ Chart1/Chart2/Chart4/Main, 2½ at night ↔ ChartMoon; the rise from home (3 frames) and from the Road ↔ Rise; descents to home, to the Road at Petal Steps, a Petal Steps visit and a Mist Lake visit; an arrival still due → the chart fades into PTL-195's arrival; Reduce Motion cross-fades; a bud swaying with no name; a passed undrawn place's name rising (chapter 6); the compass rose first in the top row in both themes; the far isle tapped; the guide card (17 cards, names no place); a real two-finger pinch (Chromium touch). No console errors.
  VoiceOver (accessibility snapshot at (1,4)): Dawn Garden, home · Petal Steps, you're here · one image 'More of the Road, still asleep'; nothing ahead named (and a test at all 81 Journey positions).
  Budget at the richest (all nine woken at night): 176 painted shapes (≤ 200), 4 loops. Soak K (WebKit): elements flat after each world is first built (3645), memory plateau ~202 MB, listeners flat, live sounds ≤ 28, idle on the chart no busier than the Isle.
  As built beyond the plan: tap areas are circles round each slot (≥ 44 pt, none overlapping, tested); the walked Road brightens one gap at a time (176 shapes vs the README's 157); the Moonlight twinkle is one halo overlay; Dawn Garden's mini uses fixed jitter offsets; the rising name's chime is petalVoice('up'); a visit's landing sings all nine stones; the bud group is role=img; history replaces one back step between chart / visit / Road; on a chapter without its own world (4–9) the world shrinks into the slot of the drawing it is (Mist Lake's) and Petal flies on to hers.
- 2026-11-12 22:15 · claude · comment: /code-review (high) on staging...feat/ptl-182-sky-chart: 10 findings — all fixed. /security-review not run: no networking, iCloud, file import or personal data (the chart only reads the Journey; nothing saved).
  Fixed (with proof):
  - [HIGH] rising from a visit jumped to her real progress mid-shrink → refresh after the world is hidden. Before: Mist Lake visit at ch 3 showed 'Cloud Library', onward stones and the play button 200 ms into the rise; after: stays restored into its slot.
  - [HIGH] gesturestart blocked document-wide (no pinch-zoom on the guide, Settings, the board) → only on the Isle and chart. Test fails without, passes with; WebKit: sheet not prevented, Isle/chart prevented with touch-action:none.
  - [MEDIUM] aria-hidden="" left the emptied buds group readable → 'true' or removed. Test fails without (14/1), passes with (15/0); snapshot no longer reads 'still asleep' when all are woken.
  - [MEDIUM] chapters 4–9: the world grew from Mist Lake's slot while Petal flew to hers → Petal now meets the world where its own Petal lands (worldToChart) and flies on to her isle. Screens before/after read; test added.
  - [MEDIUM] a lost finger stayed counted (one-finger taps swallowed until reload) → fingers forgotten on window up/cancel, lost capture, blur and hidden; a new first finger starts fresh. pinch tests: 9/5 without, 14/0 with.
  - [LOW] the wrapper's .lift class collided with existing .lift uses → .skyrise; hop()'s copy of the perch → perchAt(); stepBack folded into pushBack(kind,{replace}) and one resetChartStyles(); dead code removed; farShown() reads what distant() drew instead of querying on every touch.
  Full findings: session scratchpad ptl182-code-review.md.
- 2026-11-12 22:15 · claude · status: Ready for Development → In Progress
- 2026-11-12 22:19 · claude · status: In Progress → QA
- 2026-11-12 22:22 · claude · comment: QA gate (Brody 'happy' on the round-9 test link; rebased onto staging 4005fa6 — devlog-only commits, clean): tracker valid · tk 13/13 · web 619/619 · typecheck · build 1306 KB (app-u09jkrf2.js / app-3e6wkvcw.css, byte-identical to the build he tried) · engine 92/92. Screenshots re-read on the rebased build (WebKit iPhone 15 Pro): the rise from home at (1,4) and the chart — Dawn Garden in colour, Petal Steps pale with Petal on it, seven identical unnamed buds; descent to the Road at Petal Steps (pale, four stones lit); at (3,0) at night the chart — three isles restored, Cloud Library pale and unnamed, five buds, lanterns — and a visit to Petal Steps fully restored with no play button. chartInfo at (1,4): only Dawn Garden and Petal Steps named. No console errors.
- 2026-11-12 22:22 · claude · status: QA → In Review
- 2026-11-12 22:23 · claude · comment: branch-review · feat/ptl-182-sky-chart @ e21c4ab · no findings
  Read: web/src (chart.ts chartState/drawnPlaces, places.ts FAR_ISLE/CHART/chartFrame/worldToChart, ui/pinch.ts reducer + listener, ui/home.ts rise/descend/visit/admire/wonder/back steps/sound, petalStepsMini/mistLakeMini options, guide card, Settings Dev · Chart row, strings, the new styles/skyChart for raw colours or filters). Skipped as non-logic: the design handoff and its generator, docs, the soak variant, tests and fixtures (run green in the gate).
  Checked: back steps — rising from the Road or a visit replaces the one step there is, so back lands chart → Home Isle and visit → chart; the pinch's capture listener counts fingers before the sky's swirl; updates wait on the chart and a visit (whereNow 'place'); a board opening closes the chart at once (resetView); nothing on the chart is saved; buds carry no id or name; new strings in strings.ts; bloom tokens only, no filters.
  Vibe check: girly · chill · relaxing · fun — a sky of flowers and buds, a slow rise with no words and nothing asked, and dropping in to hear a restored place sing.
- 2026-11-12 22:23 · claude · status: In Review → Ready to Merge
- 2026-11-12 22:24 · claude · comment: Merged to staging as 99697b6 (Brody 'happy' on the round-9 test link). Done — Brody's try on the test link is the playtest, standing in (as for PTL-181, PTL-195 and PTL-202); Player One feels it after the release.
- 2026-11-12 22:24 · claude · status: Ready to Merge → Done
