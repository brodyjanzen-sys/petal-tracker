---
id: PTL-197
title: "The Home Isle blooms: reskin the Isle, Journey, close-ups and dock in the Blossom Isles look"
status: Done
priority: high
project: web
milestone: M1 First Bloom
labels: [design, ui, delight, playtest]
assignee: art-director
estimate: 8
parent: null
blocked_by: []
branch: feat/ptl-197-blossom-isles
created: 2026-11-05
updated: 2026-11-07
---

## User story

As Player One, I want my Isle to bloom into a flower floating in the sky — every place on a petal, my
picture at its golden heart — so that Petal feels like a world of its own, soft and pretty every time I
open it.

## Acceptance criteria

- [x] The Home Isle is drawn in the **Blossom Isles** look from the approved mockups (Claude Design "Petal —
      Blossom Isles", Brody approved 2026-11-05): a five-petal cherry-blossom isle on a cloud, the bell tower
      with its tulip-bud dome, the flower-arch Gate, the leaf bridge and dew stream, fairy lights on the rims;
      the Sunlit Spot (buttercup isle), Teahouse (bellflower roof), music box and Garden beds where they are today
- [x] The Heart Bloom grows from the flower's golden heart (today's growing Heart Bloom, moved and recoloured);
      with no picture set it shows a golden heart, never a silhouette
- [x] The nine Dawn Garden stones circle the heart like a necklace; the Journey glide, Petal's flights, perches
      and notebook nap all still work
- [x] Pale → colour restoration (PTL-179) works on the new drawing: first open is pearly pale with what she can
      tap in colour; each beat wakes its part; the Gate's colour arrives with the ninth stone
- [x] Moonlight: the night Isle per the mockup (indigo sky, moon, warm windows, lanterns)
- [x] The Sunlit Spot and Teahouse close-ups redrawn in Blossom (same buttons, same places to tap)
- [x] The dock: Blossom buttons and the new winding-trail Journey icon; the lit Journey dots in the darker,
      readable gold; the dots count the current place's stones
- [x] The Road onward shows on Home once Dawn Garden's Gate has opened
- [x] The puzzle board and its sky are unchanged
- [x] Every colour is a `bloom-` token (design system v8) in `styles.css` with its pale twin; no hex in the art
- [x] Light on her iPhone: no SVG filters or animated blur; shape and animation counts no higher than today's Isle
- [x] As built: the golden heart and the Gate's blossom crown are tap areas too; drifting petals wake with beat 4; the level-up moment stands on a little flower isle; the top-bar icons stay the app's own (PTL-200)

## QA test points

- Screenshots (WebKit, iPhone size) read against the mockups: Home in colour, first open (pale), mid-restore
  (beat 5), Moonlight; the Journey glide in and out; the Sunlit Spot and Teahouse close-ups; the dock in both
  themes; the Heart Bloom with and without her picture.
- Tests: places / stones / perches, the restore beats on the new art, Journey dots, Road visibility,
  strings, no-filter + shape-count budget; the WebKit soak (variants D, G, H) with no memory growth.
- A calm read by hand (`check-calm.sh` doesn't exist yet, PTL-7): no badges or counts added, Reduce Motion
  paths, no new words; no console errors.
- Device playtest: Brody tries it on the test link, then on her phone after a release.

## Vibe check
Girly (sakura, gold, lilac) · chill (soft gradients, open sky) · relaxing (slow light, nothing new to learn —
every place stays where she knows it) · fun (the tulip-dome tower, the leaf bridge, Petal napping). Calm risk:
a big visual change for her — mitigated by keeping every place and tap where it is today.

## Plan

### Approach
Her Isle becomes a flower floating on a cloud — the **Blossom Isles** look Brody chose and approved (2026-11-05). The places, the taps and her Journey stay the same; the drawing and the colours are new. Only the world screens change: Home, the Journey, the Sunlit Spot and Teahouse close-ups, the dock and the Heart Bloom. The puzzle board, its sky, the sheets and the Garden page keep today's look (decision 2).

**PTL-180 (Petal Steps) now builds on this ticket.** Petal Steps is drawn only in Blossom. So PTL-180 branches after this one merges and draws with this ticket's toolkit and colours. Its "Dawn Garden unchanged" check compares against this ticket's drawing. PTL-195 still follows PTL-180.

**1. Colours: the bloom family** (`styles.css`)
- **The tokens.** All 35 `--bloom-*` tokens come from the art director's token file (design system v8). Dawn values go in `:root` and Moonlight values under `[data-sky="moon"]`. They are the same in every theme (question 1).
- **Pale twins.** Each of the 25 world colours gets a `--bloom-<name>-pale` twin.
  - It's computed exactly like PTL-179's: keep the lightness, keep 30% of the colour, then mix in 28% pearl. Where relative colour isn't supported it falls back to a plain 35% mix with pearl.
  - The sky, sun, clouds, far isles, `pollen-ink` and `on-meadow` have no twin (the token file's rule).
- **The sleeping-beat rule.** The rule `.world:not(.wN) [data-rg="N"]` now points the `--bloom-*` colours at their twins. The old Isle twins (`--slab-*-pale`, `--peach-pale`, `--mint-pale` and the rest) go: nothing in the world uses them any more.
- **The app's existing world variables** are re-pointed as the token file says. This applies **only on the world screens** (`#home` and the level-up moment), so the flower on the board's daily seal doesn't change:
  - `--stem`, `--leaf`, `--leaf-2` → sepal-deep, sepal, meadow-light
  - `--window-glow` → window
  - `--beam` → sun
  - `--mist-a`, `--mist-b` → bloom-cloud at 40% and 22%
- **The Heart Bloom's colours.** The `--hb-*` family maps to bloom tokens:
  - pink → petal, petal-light, rim, petal-deep
  - lilac wings → bell-light, bell
  - gold → pollen, pollen-deep
  - every other `--hb-*` colour takes its nearest bloom token, so its hand-picked Moonlight hex values go.

**2. How the art is made: port the generator's geometry to TypeScript (recommended)**
The boards were drawn by the art director's Python generator, in the app's own Isle space (393×560). We port its geometry, not its output.
- **`web/src/ui/blossom.ts` (new).** The toolkit from `bcore.py`: the flower isle (notched petals, rolled rims, sepals and meadows in three-quarter view), tapered stems, smooth paths, five-petal blossoms, puff clouds, seed-stones and round trees.
  - It's pure (no page access), so it can be unit-tested.
  - PTL-180 draws Petal Steps with the same toolkit.
- **`web/src/ui/isleArt.ts` (rewritten, pure).** Dawn Garden from `bisle.py`.
  - `isleSvg(iso, label)` builds the whole Isle except Petal: the scenery, the magic, the places, the stones and the mist, in the generator's back-to-front order.
  - `ISLE_SVG`, `ISLE_DROPS` and `isleBase` go. In Blossom nothing needs dropping, because the places are drawn as places.
- **`world.ts`** keeps what needs the page: Petal's layer, `applyWorld`, `wake` and Petal's flights.

**Why not paste the boards' SVG as strings** (the way `ISLE_SVG` was done)?
- Each board bakes its own pale/awake state into its colours and carries no beat tags.
- The boards repeat small parts one shape at a time. The Home board's world is about 810 shapes.
- The stones, the Heart Bloom and the Garden beds change while she plays anyway.

Porting lets us tag every shape, merge repeated parts, and reuse the toolkit for Petal Steps. The generator is committed with the handoff for reference only; Python never becomes part of the build.

**The budget.** Today's richest Isle paints about 454 shapes: Bloom 20 with her picture, a full month of Garden flowers, every beat awake. It also has 5 gradients, 2 blur filters, 11 brightness filters and about 28 looping animations. (Measured on staging 2026-11-05; re-measured in step 1 of the work and written into a test.)

**The merging rule.**
- A five-petal blossom becomes one path plus its centre (the generator draws six shapes).
- Small parts that share a colour and a beat become one path:
  - the meadow's 25 tiny flowers → one path per colour
  - the golden heart's ring of pollen dots → two paths
  - each puff cloud → three paths
  - the fairy-light bulbs → two groups
- At phone size it looks the same.
- If it still doesn't fit, these give way first, in this order: tiny flowers on the little isles, cloud lobes, drifting petals, the hazy far isle.

**3. Beats and pale twins carry over** (PTL-179)
- **What gets a beat.**
  - Every scenery shape carries `data-rg`, on itself or on its group.
  - The places she taps, the stones, the magic and Petal carry none, so they always stay in colour.
  - Decoration in the sky (clouds, the far hazy isle, drifting petals) uses only colours that have no twin.
- **Gradients.**
  - Each beat's gradients are defined inside their own `<defs data-rg="N">`, so the same rule reaches them with no extra code.
  - The colour wash (`wake()`, `.waking`) fades `stop-color` as well as `fill` and `stroke`.
  - This gets checked in WebKit first. If Safari won't fade a gradient's colour, those shapes switch at the start of the wash, under the clearing mist and the burst of petals.
- **Dawn Garden's nine beats on the new drawing.** In `audio/places/dawn-garden.json` the ids, names and voices don't change; the nine `colour` descriptions are rewritten for Blossom.

| Beat | Magic that returns (`rb1`–`rb9`) | Colour comes back to |
|---|---|---|
| 1 lantern | the flower lantern by the first stone lights | the lantern and the little flowers by the first stones |
| 2 stream | the dew stream and the waterfall flow | the pool, the stream and the waterfall |
| 3 terrace | — (its magic is its colour) | the meadow flowers across the Isle |
| 4 old tree | the blossom tree flowers | the blossom tree, the meadows, the grass tufts |
| 5 bunting | bunting from the tower to the tree | the bell tower and its tulip-bud dome |
| 6 bridge | the leaf bridge over the stream | the two leaf islets on the stem and the stream's grassy banks (question 2) |
| 7 lights | fairy lights along the left rims | the petals' rims and undersides, the sepals and the stem |
| 8 birds | three birds come home | the lilac tree and the meadow on the high right-back petal |
| 9 gate | the Gate glows; the Road onward appears | the flower-arch Gate; the last mist lifts |

- Today, beat 3 wakes a flower-terrace group (`.restored`). That group retires, along with its two toggles in `applyWorld` and `Home.playArrival`.

**4. The mist, without blur**
- `defs()` drops both blur filters (`wSoft`, `wHoleBlur`).
- The veil becomes the boards' six soft radial-gradient puffs.
- The clearings are radial-gradient holes in its mask, growing as they do today (`.hole.on`).
- The silhouette polygon in `worldSvg()` goes.
- Other filters go too:
  - the 16 brightness filters in the old drawing (they go with it), and the one in `beats()`;
  - the chapter-2-onward colour shift on the stones (`.world.hued`, a CSS filter). The seed-stones are gold in every chapter (question 3).

**5. Where things stand** (`places.ts`, Isle units)

| | Today | Blossom |
|---|---|---|
| Heart Bloom: where the stem stands (`HEART_ROOT`, heart.ts) | (152, 287.5), leaning left | (196, 301), the golden heart; upright (`HEART_LEAN` 0) |
| Heart Bloom: tap and camera point (`PLACES.heart.at`) | (144, 248), its head | about (196, 264), its head; Petal perches about (226, 244) |
| Gate | (283, 245) | (275, 251) |
| Notebook / Petal's nap (`NAP`) | (208, 378) / (209, 361) | (210, 377) / (211, 362) |
| The nine stones | front → zigzag → Gate | a necklace round the heart: (101,314) (121,335) (153,349) (196,355) (239,349) (271,335) (293,306) (288,281) (276,258) |
| Beat spots (`BEAT_SPOTS`) | — | lantern (72,313) r46 · stream (290,330) r62 · terrace (150,332) r60 · old tree (112,236) r54 · bunting (140,214) r60 · bridge (283,320) r38 · lights (104,344) r58 · birds (230,226) r64 · gate (275,236) r74 |

- **The Heart Bloom's tap point is its head, not the golden heart** — the same as today. The flower's head grows about 40 units above where the stem stands, and the tap tests need the head inside the tap area.
- The Sunlit Spot, Teahouse, music box and Garden beds keep their points.
- The bell tower moves to (154,259) in the drawing. It isn't a place.
- `NAP` and `PATH_FOCUS` (196,300 — unchanged) move from world.ts into places.ts as plain data, ready for PTL-180's per-place Road.

**6. The Heart Bloom moves to the golden heart** (decisions 4 and 5)
- Today's growing drawing (`heartBloom.ts`) is untouched. It just stands on the golden heart instead of beside the tower, recoloured by the `--hb-*` change.
- With no picture set it already shows a golden heart (`heartCoin`), never a silhouette.
- The level-up moment and the Bloom chip follow the same colours, and the moment's backdrop takes the Blossom sky.
- `heartIsle.ts` and `heartMoment.ts` need no code change.

**7. The magic and its loops** (`beats()`)
- Each beat's magic is redrawn per the boards, with the same `rb1`–`rb9` groups and the same 1.3 s fade-in.
- Looping animations on the idle, fully restored Isle:
  - the lantern's glow pulses (1)
  - the stream and the waterfall flow (2)
  - the fairy lights twinkle in two alternating groups (2; today it's 6)
  - two birds glide; the third rides with one of them (2)
  - the Gate's glow and its rays, as one group (2; today it's 4)
- These stay as today:
  - the Teahouse lantern (1)
  - the sunbeam breathing while today's bud waits (1)
  - the stones' halos (up to 9)
  - Petal (2)
- That's about 22 against today's 28.

**8. The seed-stones** (`stonesMarkup()`)
- The markup keeps its structure and classes (`halo`, `shadow`, `side`, `top`, `ring`, `bloomlet`, `hit`). So the Journey's states and animations keep working: done, current, future, sing, lift, bloom-pop and walk-in.
- Only the look changes:
  - done stones are glossy gold with a pink blossom (one path);
  - the current stone gets a dotted ring;
  - future stones are pearl;
  - the Gate stone keeps its inner ring.

**9. The little isles and places**
- **Sunlit Spot:** a buttercup isle under the sunbeam. Today's bud stays her day's own flower (`dayFlower`).
- **Teahouse:** a sakura isle. The Teahouse wears a lilac bellflower roof, with its lantern, its windows (warm at night) and a little teapot.
- **Music box:** on its own petal islet. The lid and notes keep their classes (`.mb-lid`, `.mb-notes`).
- **Garden:** three leaf beds (`terraceBeds`). `terraceFlowers` keeps its logic (one flower per day she played).
- **Notebook:** on a twig lectern. The page still flutters (`.nb-page`).
- The parallax groups (`.far`, `.pw`) stay. The 1.3× enlargement of the Teahouse's isle in `isleBase` goes, because the new isle is drawn at size.

**10. The close-ups** (`vignettes.ts`)
- **`sunlitScene()`** follows the SunlitSpot board:
  - the big buttercup flower-isle up close, two sunbeams from the upper left;
  - the Teahouse and the Gate small in the haze, the Garden's leaf bed, Petal glancing at the bud.
  - Her day's own flower is the bud. The bud (`data-v="bud"`) and the gold open button (`data-v="open"`) work as today.
- **`teahouseScene()`** follows the Teahouse board — inside the bellflower:
  - the scalloped lilac roof, round windows, the lamp, the window seat;
  - the scrapbook (`data-v="scrap"`, with its postcard peek), the teapot;
  - the music box on its lilac pedestal (`data-v="music"`), the flower rug.
  - **The vases** (`vase()`, `data-tier`) take the board's tones: Gentle bell, Easy pollen, Medium meadow, Hard petal, Expert water.
  - **The "still warm" cup** (`data-v="resume"`) isn't on the board. It stays, redrawn in Blossom, whenever an unfinished Quiet Play puzzle is waiting.
- Both close-ups take the Blossom sky, and Moonlight comes from the bloom night values. They're still `display:none` when closed.

**11. The dock and the buttons** (`home.ts`, `dom.ts`, `styles.css`)
- **The Journey icon** (`dom.ts`, `journey`) becomes the winding trail of seed-stones to a pennant (the Icons board). It's used in the dock, on the stone-to-play button and in the Dev row.
- **The three dock buttons** become Blossom pebbles, per the Icons board. Rim light and shadows use bloom tokens, with no hex.
  - **Today:** gold, with rays — also gold at night now.
  - **Journey:** a lilac seed-stone.
  - **Play:** a meadow-green pebble; the teacup is drawn in `bloom-on-meadow`.
- **The Journey dots.** `refresh()` lights `litDots(journey)` dots: the stones solved in the current place. Today all nine show lit from chapter 2 on.
  - Lit dots are `bloom-pollen-ink` (3.9:1 on the sky); unlit dots are a faded bell-deep.
- **Pebbles and marks.** The Bloom chip, the Journey's back button (`#jBack`) and the close-ups' back button (`.vback`) become the Blossom pebble. The tier marks on the stone-to-play button (`#jGo .jtier`) use on-accent, or a faded on-accent when unlit.
- **No new words.** The dock's existing words — the three captions, the button labels, "Step onto stone n of 9" — move from home.ts into strings.ts while we're in that markup.

**12. The Blossom sky** (`styles.css`, `index.html`, `ui/app.ts`)
- The world screens get the three-stop sky (sky-top → sky-mid → sky-bottom) with a soft sun haze at the upper left. At night it turns indigo, with a crescent moon at the upper right; the canvas already draws the stars.
- **How:** it's a fixed layer behind the petal canvas (`.wsky` in index.html).
  - It shows while Home is the view: `show()` sets `data-view` on the page, and the layer cross-fades over 0.45 s with the views.
  - The moon is `display:none` by day.
- The status-bar colour follows it (`app.ts`).
- `canvas.ts` doesn't change: it only draws the drifting petals and the stars.

**13. The Road onward**
- From the Gate, seven small golden seed-stones float up into the sky (the Main board).
- They show only once Dawn Garden's Gate has opened (decision 3):
  - `roadOnward(journey)` in restore.ts: Dawn Garden fully restored — chapter 2 onward, or Dev · Isle at 9;
  - in the page, they ride on the existing `.clear` class, so they fade in at the finale with the last mist.

**14. Dawn Garden's postcard** (`postcard.ts`)
- Today the postcard's picture is built from `ISLE_SVG`, which goes, so the picture moves to the Blossom Isle.
- It uses `isleSvg` in a flat variant: each gradient becomes its middle colour, with no `<defs>` and no ids, because a scrapbook page shows many cards and cards flip.
- Its overlays are redrawn from the new magic.
- The `tint-<place>` palettes (for places not drawn yet) re-point bloom tokens instead of the old ones.
- Her existing postcard upgrades by itself (question 4).

**15. Light on her iPhone** (PTL-188 rules)
- No SVG filters, no animated blur and no CSS filters on the Isle.
- Colour changes only by class, once per beat; the wash is a one-off per beat.
- No per-frame custom properties.
- Close-ups and the moon are `display:none` when unseen.
- The camera stays one transform.
- A budget test covers the shape and loop counts, and a runtime check in WebKit (see QA) covers what actually runs.

**16. The per-place Road stays in PTL-180** (its part 1). Why:
- This ticket changes how things look, not how places work.
- Keeping them apart means Brody tries one big visual change on its own.
- PTL-180's refactor gets a finished drawing to prove itself against ("Dawn Garden unchanged").
- The estimate holds: 8 here, about 13 with the refactor.

This ticket only leaves the door open for it: the drawing is pure, the toolkit is shared, and Dawn Garden's numbers (stones, beat spots, nap, path focus) all live in places.ts.

**Order of work**
1. Measure today's budget into a test, and check in WebKit that a gradient's colour fades during the wash.
2. Tokens, twins and the sky.
3. Toolkit, Isle, beats and mist.
4. Places, stones and the Heart Bloom.
5. Close-ups, dock and postcard.
6. Tests, screenshots and the soak.
7. Handoff and docs.

### Files / areas
- **`web/src/styles.css`:**
  - bloom tokens (Dawn and Moonlight), the `--bloom-*-pale` twins and the sleeping-beat rule re-pointed to them; old Isle twins removed;
  - the world-only variable changes (`#home`, `.hmoment`) and the `--hb-*` change;
  - the `.wsky` layer, sun haze and moon;
  - Isle, place, stone and magic rules restyled; the wash includes `stop-color`; `.world.hued` removed;
  - dock, Bloom chip, back pebbles, tier marks and dots; vases; postcard tints; the Reduce Motion list.
- `web/src/ui/blossom.ts` (new, pure): the geometry toolkit ported from `bcore.py`.
- `web/src/ui/isleArt.ts` (rewritten, pure): `isleSvg()` — Dawn Garden in Blossom, tagged; it replaces `ISLE_SVG`, `ISLE_DROPS` and `isleBase`.
- `web/src/ui/world.ts`: composition only — Petal's layer, `applyWorld` (no `.restored`, no hue), `wake` (also fades gradient colours), flights; `NAP` and `PATH_FOCUS` imported from places.ts.
- `web/src/places.ts`: new Heart Bloom, Gate and notebook points; `STONES`, `BEAT_SPOTS`, `NAP`, `PATH_FOCUS`; `litDots()`.
- `web/src/restore.ts`: `roadOnward()`.
- `web/src/heart.ts`: `HEART_ROOT` (196,301), `HEART_LEAN` 0; comments.
- `web/src/ui/heartBloom.ts`: comments only (the drawing is unchanged).
- `web/src/ui/vignettes.ts`: `sunlitScene()` and `teahouseScene()` redrawn; vase tones.
- `web/src/ui/home.ts`: dock markup (words from strings.ts), dots via `litDots()`.
- `web/src/ui/dom.ts`: the `journey` icon.
- `web/src/ui/postcard.ts`: Dawn Garden's picture from the Blossom drawing (flat).
- `web/src/ui/app.ts`: `data-view` on the page in `show()`; status-bar colour on Home.
- `web/src/index.html`: the `.wsky` layer.
- `web/src/strings.ts`: the dock's words moved in. No new words.
- `audio/places/dawn-garden.json`: the nine `colour` descriptions only.
- `web/test/places.test.ts`, `web/test/heart.test.ts`, `web/test/restore.test.ts`: art sections rewritten. `web/test/blossom.test.ts` (new): budget, no filters, no hex, dots, Road onward, postcard.
- `web/scripts/soak.ts`: no change expected (variants D, G, H and R exist).
- `design/handoffs/2026-11-05-blossom-isles/` (below).
- `design/brief.md`: §5, journey icon = a winding trail of seed-stones to a pennant.
- `docs/game-design/world-bible.md`: §3.1 Dawn Garden, a "Look, as built in Blossom" note.
- `docs/devlog.md`.

### Design source
`design/handoffs/2026-11-05-blossom-isles/`, committed on the branch:
- **`README.md`:** what each board shows; Brody's five calls (2026-11-05); the deviations below; how the boards were made and how to open them.
- **The seven boards:** `Main`, `HomePale`, `HomeMoonlight`, `Journey`, `SunlitSpot`, `Teahouse`, `Icons` (`.dc.html`), plus `canvas.json`.
  - They're from the Claude Design canvas "Petal — Blossom Isles", built on the Petal design system v8. As in earlier handoffs, its `ds/` folder isn't copied.
- **`blossom-tokens.json`:** the 35 bloom tokens (Dawn and Moonlight), contrast notes, the pale-twin rule, what the world no longer uses, and the web-variable mapping.
- **`generator/`:** `bcore.py`, `bisle.py`, `bhome.py`, `btokens.py`, `colour.py`, `check.py`, plus `bsteps.py` and `bps.py` (Petal Steps shares the core; PTL-180's handoff points here).
  - Reference only. Its output paths point at the scratchpad, and the README says so.
- **`renders/`:** the PNG renders, so Brody can look without opening Claude Design (question 6).

Approving this plan approves these boards as the source; Brody approved the look and the mockups on 2026-11-05.

**Known deviations:**
1. **Heart Bloom:** the boards draw a stand-in (three petals, two lilac wings). We keep today's growing Heart Bloom (decision 4).
2. **Road onward:** the Journey board shows it at beat 4. It appears only once the Gate has opened (decision 3).
3. **Beat 6:** the boards wake nothing for it. Ours wakes the leaf islets and the stream's banks.
4. **Today's bud** is her day's own flower, not the boards' pink tulip: on Home, in the close-up and in the dock.
5. **The warm cup** isn't on the Teahouse board. It's kept.
6. **Merged parts** — and, if needed, a few fewer tiny flowers or cloud lobes — to stay inside today's shape budget.
7. **No board for:** the Moonlight close-ups, the Heart Bloom at other Blooms, a full Garden, the level-up moment. These are drawn from the tokens, and Brody judges them at the try-it stop.

### Non-code steps
- **Brody:** answer the questions below (a word each is enough).
- **Brody:** peek at her phone's Settings → Theme without asking. If she wears a theme other than Dawn, question 1 matters more.
- **Try it** on the test link with `?dev`:
  - Home by day, and by night (Settings → Theme → Moonlight).
  - Settings → Dev · Isle, 0 to 9: watch each beat wake.
  - Dev · Bloom 1, 5, 12, 20, with and without a picture.
  - The Journey, in and out.
  - The Sunlit Spot; the Teahouse (start and leave a Quiet Play puzzle to see the warm cup); the scrapbook's postcard.
  - His Android is fine; an iPhone too if he can borrow one.
- **Player One** sees it at the next "release" (`playtest`). It isn't a secret.

### Branch
`feat/ptl-197-blossom-isles`, from `staging` (nothing blocks it: PTL-178, PTL-179 and PTL-183 are merged), squash-merged back. PTL-180 branches after this merges; PTL-195 after PTL-180.

### QA
- **Unit tests (`bun test`):**
  - **Places:**
    - every place routes to its destination;
    - a tap on the Heart Bloom's head goes to the Heart Bloom at every Bloom 1–20;
    - a tap on any stone goes to the Road;
    - taps 10 units off a place still reach it; every tap area is ≥ 44 pt;
    - open sky belongs to no place; the Teahouse and music box split the space between them;
    - Petal perches beside the head, not inside it;
    - every stone and its perch sit inside the Journey view at its strongest zoom, at 375×812 and 430×932;
    - the nap spot sits above the notebook and off every stone.
  - **Heart Bloom on the Isle:**
    - the head stands over the golden heart, clear of the tower and the lilac tree, above the gold's rim;
    - the "geometry is the drawing's own" test, with the new root.
  - **Restore on the new art:**
    - every scenery shape has a beat 1–9 (its own or its group's), and every beat has shapes — including 6;
    - places, stones, magic and Petal carry no beat; untagged decoration uses only twin-less colours;
    - every bloom colour used by scenery has a `--bloom-*-pale` twin and is swapped in all nine rules;
    - a beat's gradients sit inside that beat's tag;
    - twins are computed (no hex), with the fallback;
    - beats pair with `BEAT_SPOTS` in order.
  - **Journey dots:**
    - (chapter, step) (0,4) → 4 lit; (1,0) → 0; (1,8) → 8.
    - In code chapters start at 0, so (1,0) is Petal Steps' first stone.
  - **Road onward:**
    - hidden throughout chapter 1 (code 0);
    - shown from chapter 2 (code 1) and at Dev beat 9.
  - **Budget:**
    - `isleSvg` plus the Heart Bloom at its richest has no `<filter`, no `filter:` / `filter=` and no blur;
    - painted shapes ≤ today's count, and elements with looping classes ≤ today's — both measured in step 1 and recorded with the commit they came from;
    - no hex colours in the art (masks use `white`/`black`);
    - gradient definitions are counted and reported.
  - **Postcard:** Dawn Garden's picture has no `<defs>`, no ids and no hex.
  - **Strings:** no new words; the dock's words come from strings.ts.
- **Gate:** `scripts/tk validate`, tk tests, web `bun test`, `bun run typecheck`, `bun run build`, engine tests.
  - `check-calm.sh` doesn't exist yet (PTL-7), so the calm read is done by hand: no badges or counts added, Reduce Motion paths, no new words.
- **Screenshots.** Playwright WebKit with the iPhone 15 Pro profile (393×852, the boards' own size, so each shot lies over its board), plus Chrome at 375×812 and 430×932. Each one opened and compared with its board:
  - Home in colour (chapter 2, step 8, Bloom 6 with her picture) ↔ Main
  - First open, (0,0), with the greeting ↔ HomePale
  - Home at beat 5; the Journey at (0,4) ↔ Journey
  - Moonlight at 23:30 with Petal napping ↔ HomeMoonlight
  - The Journey glide: three frames in, three out; the Reduce Motion cross-fade
  - Sunlit Spot before and after today's puzzle ↔ SunlitSpot
  - Teahouse with and without the warm cup ↔ Teahouse; both close-ups in Moonlight
  - The dock in both themes ↔ Icons; the stone-to-play button; the back pebbles
  - The Heart Bloom at Bloom 1, 5, 12 and 20, with and without a picture (a golden heart, never a silhouette); the level-up moment
  - Road onward hidden at (0,8), shown at (1,0)
  - Each beat 1–9 waking via Dev · Isle, including a mid-wash frame in WebKit
  - Dawn Garden's postcard in the scrapbook
  - A puzzle board beside staging's (unchanged)
  - No console errors.
- **Runtime budget (WebKit):** on the idle Isle at beat 9, Bloom 20, count `svg.world` elements and `document.getAnimations().length`, side by side with staging.
- **WebKit soak** (`web/scripts/soak.ts`, iPhone 15 Pro profile), side by side with staging:
  - **D:** idle on the restored Isle.
  - **G:** 20 glides.
  - **H:** Heart Bloom 12 → 20, then Moonlight.
  - **R:** the nine arrivals, each waking a beat's gradients.
  - **Pass:** memory levels off like staging's; CPU and GPU no more than a few points higher; the page's element count flat; live sounds bounded.
- **Playtest:** Brody on the test link, then Player One after the release. "Does it feel like your Isle bloomed?"

### Vibe check
- **Girly:** sakura petals, a tulip-bud tower, a bellflower teahouse, gold and lilac.
- **Chill:** soft gradients, an open periwinkle sky, mist as clouds rather than fog.
- **Relaxing:** slow light, and every place and tap where she knows it.
- **Fun:** the leaf bridge, fairy lights, Petal napping on its notebook, the Road floating off into the sky.
- **Calm risks:**
  - **A big visual change.** Every place keeps its spot, and her progress is untouched. Her path changes shape: the first stone is now at the left, and the stones circle the heart. The stone she's on is the same.
  - **Pale has to feel dreamy, not grey.** It uses PTL-179's pearl formula.
  - **No new words.**

### Estimate
8 is right. It would be about 13 with PTL-180's per-place Road, which is one reason that stays there. The two real risks — the shape budget and fading gradient colours in Safari — are both checked first.

### Decisions (Brody, 2026-11-05: "approve" — the recommended answers)
1. **Themes:** the world screens wear Blossom in every theme; her theme (Sakura, Peach, Mint, Strawberry…) still
   colours the board and sheets. "Themed Blossom skies" can be a follow-up if she misses it.
2. **Beat 6:** the leaf bridge's beat also brings back the two leaf islets on the stem and the stream's banks.
3. **Seed-stones** stay gold in every chapter (the chapter-3-on colour-shift filter goes).
4. **Dawn Garden's postcard** is redrawn in Blossom, so her card upgrades.
5. **The level-up moment's backdrop** takes the Blossom sky.
6. **PNG renders** go in the handoff (about 3–4 MB).


### As built (folded in at In Review, 2026-11-07)
Brody tried it on the test link and said "happy" (round 5). What changed from the plan as written:
- **The drifting petals wake with beat 4**, with the old tree's blossom. There is no pink token without a twin, so they can't be untagged decoration.
- **The level-up moment's ground** is redrawn as a small flower isle with a golden heart (`heartMoment.ts` and CSS). The plan said this file needed no change.
- **The mist** is at opacity .9/1, because the gradient puffs are fainter than the old blurred veil.
- **`stonePerch` and `journeyZoom`** moved into `places.ts` too, beside `NAP` and `PATH_FOCUS`.
- **Tap points.** The Heart Bloom's head is (196, 261). Two extra tap areas (`Place.also`, which never steal taps from other places):
  - the golden heart at (196, 302), r 28, also opens her Bloom;
  - the Gate's blossom crown at (275, 205), r 26, also opens the Journey.
- **The current stone's dotted ring** reuses its halo, so it adds no shape.
- **The Bloom chip's petals** are bloom pink on Home (`--lf-on` / `--lf-off`). The board's chip keeps her theme's colour.
- **Arrival touches.** The music box's lid opens when she arrives, and the notebook's page turns.
- **The postcard** uses its own crop (`CARD_VIEW`). Its picture is built the first time a card needs it, then kept. It has 213 shapes, about 42 KB a card. The `tint-*` palettes re-point bloom tokens by role.
- **Faded parts stop being painted.** Once the mist, the Road and any magic not yet back have faded out, they go `visibility:hidden`. This is for idle GPU.
- **Kept as is:** the top-bar icons are still the app's own, not the Icons board's (follow-up PTL-200).
- **What gave way** to stay in budget: the Sunlit Spot meadow's 7 tiny flowers, one thin cloud wisp, and the stones' gloss stroke.
- **The numbers.** Staging's richest Isle: 442 painted shapes, 26 loops, 2 blurs and 32 CSS-filtered elements. This branch: 441 shapes, 26 loops, 0 filters, 37 gradients. Running animations 31 → 22. WebKit soak: GPU memory about 50 MB lower. Idle GPU is 33% against 29% — the one number to watch on her phone.
- **Safari check (step 1):** WebKit does fade a gradient's `stop-color`, so the fallback wasn't needed.

## Activity

- 2026-11-05 21:36 · claude · created in Todo
- 2026-11-05 21:37 · brody · comment: Brody approved the Blossom Isles mockups in chat (2026-11-05): canvas 'Petal — Blossom Isles' https://claude.ai/artifact/TNJREWSML1PZSiYZ8tZAdX (v2) and Petal Steps in Blossom https://claude.ai/artifact/MTx61uQDVSwW6GPpDdwYbP (v9), plus the five reskin calls: Journey dots count the current place's stones; the puzzle board and its sky stay unchanged; the Road onward shows on Home once Dawn Garden's Gate opens; keep today's growing Heart Bloom, moved to the golden heart and recoloured; no picture → a golden heart, never a silhouette. Also the winding-trail Journey icon.
- 2026-11-05 22:02 · claude · plan written
- 2026-11-05 22:02 · claude · status: Todo → Awaiting Approval
- 2026-11-05 22:11 · claude · plan revised
- 2026-11-05 22:11 · brody · comment: Plan approved in chat (2026-11-05: 'commit, approve'), with the recommended answers to all six questions — recorded in the plan's Decisions.
- 2026-11-05 22:11 · brody · status: Awaiting Approval → Ready for Development
- 2026-11-05 22:14 · claude · branch: none → feat/ptl-197-blossom-isles
- 2026-11-06 07:58 · claude · comment: Implement pass done on feat/ptl-197-blossom-isles (52e9f15 handoff · 2d8b5c4 toolkit · 72bc2de the Isle/Journey/close-ups/dock · a0e3acf docs · b18bb53 paint fix · acdf6ed review fixes). web 370/370 · typecheck clean · build ok. Step 1: staging's richest Isle = 442 painted shapes, 26 loops, 2 blur + 32 CSS-filtered elements; WebKit does fade gradient stop-color (no fallback needed). Branch: 441 painted shapes, 26 loops, 0 filters, 37 gradients; runtime getAnimations 31 → 22. WebKit soak D/G/H/R vs staging: GPU memory ~50 MB lower throughout; idle GPU 33% vs 29% (the one number to watch on device), glides and arrivals below staging; no errors. Screenshots (WebKit 393×852 + Chrome 375/430) read against all seven boards.
- 2026-11-06 07:58 · claude · comment: /code-review (high, once): 10 findings, all fixed in acdf6ed — (1+5) the Heart Bloom's stir pivoted on the old PTL-178 root via a stale CSS rule → origin now set inline from HEART_ROOT, CSS copies deleted; (2) postcard birds painted black outside .world → own stroke (var(--ink-soft)); (3) postcard picture built lazily and trimmed (250 → 213 shapes, 65.9 → 42.1 KB per card); (4) the golden heart and the Gate's blossom crown now reach their places (Place.also; no stolen taps); (6) status-bar colours read once per theme change, not per view change; (7–10) shadowed f → flower, roadOnward() art → roadOnwardArt(), haze via the shared gradient table, geometry imported from places.ts. New tests fail on b18bb53 (4 fail) and pass after. Full text: scratchpad review-PTL-197.md.
- 2026-11-06 07:58 · claude · comment: As-built notes (fold into the plan at In Review): drifting petals wake with beat 4 (no twin-less pink token); the level-up moment's ground block redrawn as a small flower isle with a golden heart (heartMoment.ts + CSS); mist opacity .9/1 (puffs are faint); stonePerch/journeyZoom moved to places.ts; heart tap point (196,261) + golden-heart area (196,302) r28, Gate crown area (275,205) r26; current stone's dotted ring reuses its halo; Bloom chip petals bloom-pink on Home via --lf-on/--lf-off; music-box lid opens on arrival, notebook page turns; postcard crop CARD_VIEW; tint-* palettes re-point bloom tokens by role; faded mist/Road/unreturned magic go visibility:hidden after their fade (idle GPU). Kept: top-bar icons are the app's own (board differs — follow-up). Give-way used: the Sunlit Spot meadow's 7 tiny flowers, one thin cloud wisp, the stones' gloss stroke.
- 2026-11-06 07:58 · claude · status: Ready for Development → In Progress
- 2026-11-07 11:21 · claude · status: In Progress → QA
- 2026-11-07 11:26 · claude · comment: QA gate (round 5, rebased onto staging cea897e → tip d06813d): tracker valid · tk 13/13 · web 370/370 · typecheck clean · build ok (app-16bt3z0k.js — byte-identical to the test link Brody tried) · engine 92/92. WebKit iPhone-15-Pro screenshots re-read: Home colour / pale / beat 5 / Moonlight nap, Sunlit Spot, Teahouse warm+cold (dawn, moon), dock, Heart Bloom 1/5/12/20 with and without a picture (golden heart, no silhouette), level-up moment, daily board unchanged; no console errors.
- 2026-11-07 11:26 · claude · status: QA → In Review
- 2026-11-07 11:27 · claude · comment: branch-review · feat/ptl-197-blossom-isles @ d06813d · no findings
  Reviewed: every web/src and web/test change (places, restore, heart, strings, app, dom, home, heartBloom, heartMoment, world, isleArt, blossom, vignettes, postcard, styles.css: tokens, Reduce Motion list, no filters). Skipped as reference-only (not built): the handoff boards, blossom-tokens.json, canvas.json, generator/*.py, renders/*.png. Checked: every close-up tap hook kept (bud/open/back/scrap/music/resume, 3 vase tiers); the also-areas don't overlap the stones; the night status bar keeps its colour (--sky-top under moon = the old value); new loops all in the Reduce Motion lists; hex only in token definitions.
  Vibe check: girly (sakura, gold, lilac) · chill (soft gradients, open sky) · relaxing (every place where she knows it) · fun (tulip-dome tower, leaf bridge, Petal napping) — no Calm Contract risk found.
- 2026-11-07 11:28 · claude · plan revised
- 2026-11-07 11:28 · claude · status: In Review → Ready to Merge
- 2026-11-07 11:28 · claude · comment: merged to staging as 4f7df65 (Brody's 'happy', /milestone-work round 5). Outstanding (playtest): Player One feels it on her phone after the next release.
- 2026-11-07 11:28 · claude · status: Ready to Merge → Done
