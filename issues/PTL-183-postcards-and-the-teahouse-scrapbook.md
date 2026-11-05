---
id: PTL-183
title: "Postcards & the Teahouse scrapbook"
status: Done
priority: medium
project: web
milestone: M1 First Bloom
labels: [feature, delight, playtest]
assignee: game-designer
estimate: 3
parent: null
blocked_by: [PTL-177]
branch: feat/ptl-183-postcards-scrapbook
created: 2026-11-02
updated: 2026-11-04
---

## User story

As Player One, I want a postcard and a little keepsake from every place I restore, kept in a scrapbook in the Teahouse.

## Acceptance criteria

- [x] Each finale slides a postcard (the restored place, a stamp, the date) into the scrapbook; keepsakes per world-bible §3 (seed pouch, blossom bookmark, mist pearl…)
- [x] Scrapbook in the Teahouse: washi-tape pages, postcards + keepsakes, pressed flowers later
- [x] Included in the backup file
- [x] Places finished before this shipped get a back-filled postcard with a heart where the date would be (Brody's decision); pressed flowers stay a follow-up

## QA test points

- Screenshot after Dawn Garden finale and the scrapbook page; backup round-trip keeps them.
- Vibe: girly · fun

_Plan via /ticket-plan._

## Plan

### Approach
Every place she wakes sends her a **postcard**: a little picture of the place, a stamp and the date.
She also brings home one **keepsake**. Both go into the **scrapbook** on the Teahouse window seat,
which PTL-177 draws but leaves inert. This ticket makes them real. Pressed flowers come later.

1. **What gets saved.** Her save gets one new part, `scrapbook`, holding one postcard per place
   she has restored:
   | Field | What it is |
   |---|---|
   | `place` | The place's id (`dawn-garden`, `petal-steps`…). It's an id rather than a chapter number, so a postcard always stays with its place. |
   | `date` | Her local day of the finale (YYYY-MM-DD). Empty for postcards that are back-filled (step 6). |
   | `stamp` | Which little stamp is on it. One of six (finch, teacup, heart, star, blossom, moon), picked at random when the card is sent. A finale after dark always gets the moon. |
   | `seen` | Whether she has looked at it in the scrapbook yet. |

   The keepsake isn't stored separately. Each place has exactly one keepsake, so the postcard *is*
   the record that she brought it home. That means one list, nothing that can drift out of step,
   and an easy import for the native app at Christmas. The pure logic goes in a new `keepsakes.ts`
   (shaped like `petal.ts`) and is tested without a browser.

2. **Keepsakes and Petal's line for each place** (world-bible §3), in the app's current Road order*:
   | # | Place | Keepsake | Petal's line on the back |
   |---|---|---|---|
   | 1 | Dawn Garden | a seed pouch with her garden's very first flower on it | "The fountain sings again." |
   | 2 | Petal Steps | a pressed blossom bookmark | "The petals are dancing!" |
   | 3 | Mist Lake | a mist pearl | "Listen… the lake hums." |
   | 4 | Cloud Library | a tiny book | "Every page is singing." |
   | 5 | Lantern Bridge | a paper lantern charm | "The lanterns are lit!" |
   | 6 | Moon Pool | a moonstone | "The moon came down!" |
   | 7 | Sea Glass Shore | sea glass in the colour of the theme she has chosen | "The waves sound happy." |
   | 8 | Star Orchard | a star in a jar | "I picked you a star." |
   | 9 | Sky Palace | a little golden bell (on the web). The bible's First Song cylinder arrives with the native app and is *added* next to the bell, never swapped for it. | "Every song, all together." |

   *The app's order differs from the bible at stops 5 and 7. That's flagged separately. Because
   postcards are keyed by place id, they stay correct if the order is fixed later.

3. **The finale moment** (Dawn Garden first). The postcard is written into her save at the moment
   she solves the ninth stone, in the same save that moves the Journey on (`play.ts`). So it is
   never lost, even if she closes the app straight away. Then, in the finale part of `arrive()`,
   after the gate opens and Petal says "Oh — it's singing!" and before the next place is named:
   1. A postcard rises gently to the middle of the screen, picture side up, with its keepsake
      taped to one corner with washi tape.
   2. The stamp presses on with a small bounce, one in-key note and a tiny haptic. The postmark
      fills in the place name and the date.
   3. The card rests about 1.5 s (a tap hurries it along), then slides away toward the Teahouse.
      Petal glances after it.
   4. The Road carries on as it does today, and the next place is named.

   This adds about 3 s. The sounds reuse existing in-key cues (stamp = `music.petal`, slide =
   `music.plant`), so there's no new audio. With Reduce Motion, the card fades in, rests and fades
   out.

4. **The scrapbook in the Teahouse** (the PTL-177 close-up):
   - The scrapbook on the window seat becomes tappable (at least 44 pt, VoiceOver label
     "Scrapbook"). While a postcard is unseen, its corner peeks out of the book: it stays still,
     with no glow and no dot. Petal glances at it once when she arrives.
   - **Tap:** the book lifts off the seat and opens. The cover swings open and the Teahouse dims
     behind it. If there's an unseen postcard, the book opens on that page and the postcard is
     pressed into place as she arrives (the washi tape smooths down, with a soft note). Otherwise
     it opens on the cover. A postcard counts as seen once its page has been open.
   - **Cover:** "{name}'s scrapbook" (or "Scrapbook" if she has no name set) in Fraunces italic,
     on peach cloth with a rose washi strip.
   - **Pages:** one per restored place, in Road order. The place name is lettered at the top. The
     postcard is held on by two strips of washi tape in that place's colours, tilted slightly (the
     tilt alternates from page to page). The keepsake sits below it with a tiny handwritten label,
     plus a doodle or two.
   - **Tap a postcard** and it flips over. The back shows Petal's line, the stamp and the postmark.
     **Tap a keepsake** and it wiggles and chimes (for the seed pouch, a seed hops out).
   - **Turning pages:** swipe, or tap the arrows at the page edge (at least 44 pt), with a soft
     paper whoosh (`music.glide`). The back button, or a swipe down, closes the book back onto the
     seat.
   - **Before her first finale:** the cover opens to a single page with one line: "Postcards from
     every place you wake will live here." There are no empty slots, no outlines of places still to
     come, and no "1 of 9".
   - "How Petal works" gets one new question: "What's the scrapbook?"

5. **Postcard pictures.** Dawn Garden's postcard shows the restored Isle she already knows,
   reusing the existing Isle art, cropped, in full colour under a dawn sky. Places that aren't
   drawn yet show the Isle the way she saw it on that part of the Road (today, later chapters reuse
   the Isle with a colour shift), with the place's name lettered on. Each place ticket (PTL-180
   Petal Steps, PTL-181 Mist Lake, and so on) adds its own picture. Postcards are drawn from the
   place id every time they're shown, so hers upgrade on their own and there's nothing to migrate.

6. **If she finished places before this ships (back-fill).** Whenever her save is loaded,
   imported or merged, every place behind her on the Road that has no postcard gets one. These
   cards are undated, because the app never recorded the day she finished; the postmark shows a
   little heart instead of a date. They get the heart stamp and start unseen, so the first time
   she visits the Teahouse after the update, a postcard is peeking out waiting for her. Running it
   again never creates duplicates and never overwrites a dated card.

7. **Backup and two open copies.** Postcards live in the same save, so Settings › Backup already
   includes them. Sanitize repairs anything odd (an unknown place, a bad date or stamp, duplicates,
   too many cards) without crashing. When two copies merge, every postcard from both is kept. If
   both copies have a card for the same place, the dated one wins (the earliest date if both are
   dated), and it counts as seen if it was seen on either copy. After merging, back-fill runs again
   against the merged Road.

8. **Performance (PTL-188 rules).** The book is built when it opens and removed when it closes.
   Animations use only transforms and opacity, with no animated blur and no per-frame work.

**Out of scope** (each becomes a new Backlog ticket once this plan is approved): pressed flowers in
the scrapbook on the web (linked to PTL-85/86). Real postcard pictures come with each place's own
ticket (PTL-180, PTL-181…).

### Files / areas
- `web/src/keepsakes.ts` (new, pure): place ids, the keepsake table, the postcard type, awarding a postcard (including the stamp pick), back-fill, sanitize, merge, and the seed pouch's flower (her first garden day)
- `web/src/store.ts`: `scrapbook` added to the save in fresh, sanitize (plus back-fill) and merge; export and import pick it up automatically
- `web/src/ui/play.ts`: award the postcard at the ninth stone, in the same save as the Journey moving on
- `web/src/ui/home.ts`: the postcard moment inside the finale part of `arrive()`
- `web/src/ui/postcard.ts` (new): postcard front and back, the six stamps, the nine keepsakes (small SVGs), and the picture registry (Dawn Garden from `isleArt.ts`, with a colour-shifted fallback for undrawn places)
- `web/src/ui/scrapbook.ts` (new): the book itself — opening and closing from the Teahouse, cover, pages, page turns, the flip, the tape-in
- `web/src/ui/vignettes.ts` (from PTL-177): the scrapbook becomes a button, plus the peeking corner and Petal's glance
- `web/src/main.ts`: QA hooks — `__petal.arrive` and `journeyTo` award and back-fill the same way real play does; new `__petal.scrapbook()` opens the book
- `web/src/styles.css`: postcard, stamp press, book opening, page turn, flip, washi tape, Moonlight, Reduce Motion (existing colour tokens only)
- `web/src/strings.ts`: `S.scrapbook` (cover, empty page, labels, keepsake names, Petal's nine lines) and one FAQ entry
- `web/test/keepsakes.test.ts` (new)
- `docs/game-design/progression.md` § Collections: postcards and keepsakes as built, the no-checklist rule, and the data shape for the native import
- `docs/devlog.md`

### Design source
**What exists:** `design/handoffs/2026-11-02-petal-world-v0/Teahouse.dc.html` (approved as a
design source through PTL-177). It draws the closed scrapbook on the window seat: a peach cover, a
darker spine, a cream card peeking out and a rose washi strip. The scrapbook's palette and closed
look come from there. Content comes from world-bible §3 (keepsakes) and §5 (postcards: picture,
little stamp, date). Dawn Garden's picture is the existing Isle art.

**What's missing:** there is no mockup for the opened scrapbook, the postcard, the stamps or the
keepsakes (the handoff README lists "the scrapbook spread" under "Not made yet").
**Recommendation:** draw them in the World style (the Teahouse palette, Fraunces italic labels,
existing CSS colour tokens) and Brody judges them at the try-it stop. That's the route PTL-177
took for its pieces without a mockup, and it keeps the estimate at 3. If Brody would rather see a
mockup first, an art-director Claude Design pass (postcard front and back, one scrapbook page, the
cover, the stamps, the keepsakes) happens before work starts, and that bundle becomes the design
source. That adds about a day. Any deviations get noted on the ticket during work.

### Non-code steps
Brody tries it on the preview link. The QA hook replays the Dawn Garden finale, and I'll walk you
through it. Then: open the scrapbook in the Teahouse, flip a postcard, and Save and Restore a
backup. After that, Player One plays it in the next release (playtest). Her link only changes on
"release". Suggest adding the `playtest` label: the finale moment and how the book feels can't be
unit-tested.

### Branch
`feat/ptl-183-postcards-scrapbook`, branched from `staging` after PTL-177 lands, and
squash-merged back into `staging`. **Blocked by PTL-177** (it needs the Teahouse close-up).
PTL-180 stays blocked by this ticket.

### QA
- **Unit tests (`bun test`, `keepsakes.test.ts`):**
  - A finale awards exactly one postcard for the finished place, dated her local day. Awarding twice doesn't duplicate it. At night the stamp is the moon; by day it's one of the other five (seeded random).
  - Back-fill: with the Road at Petal Steps and no scrapbook, she gets one undated, unseen Dawn Garden card. At Dawn Garden she gets none. At chapter 3 she gets three, in Road order. A dated card is never overwritten. A Road position past the end never produces more than nine cards.
  - Sanitize repairs garbage without throwing: not a list, unknown place, bad date, unknown stamp, duplicates, 500 entries, `<script>`.
  - Export then import keeps every postcard exactly (place, date, stamp, seen).
  - Merge keeps every place from both copies. A dated card beats an undated one, the earliest date wins, and a card is seen if it was seen on either copy. The result is the same whichever way round the two copies are merged. Old saves without a scrapbook merge cleanly.
  - Every place has a keepsake name and a Petal line in `S.scrapbook`, and each line is 6 words or fewer. The seed pouch's flower is the flower from her first garden day.
- **Gate:** `scripts/tk validate`, tk tests, web `bun test`, `bun run typecheck`, `bun run build`, engine tests.
- **Screenshots** (Chrome at 375×812 and 430×932; every screenshot is opened and looked at):
  - Dawn Garden finale (`__petal.arrive(0, 8)`): the postcard with its stamp and date, then the moment after (card gone, Petal Steps named).
  - Teahouse: with a postcard peeking out (unseen) and without (seen).
  - Scrapbook: the empty first page (fresh save); the Dawn Garden page (postcard and seed pouch); the postcard flipped; a back-filled undated card (heart postmark); turning to page 3 (`journeyTo(3, 0)`).
  - Moonlight versions (with the moon stamp), Reduce Motion frames, and no console errors.
  - Backup round-trip: Settings › Backup › Save, clear site data, Restore, then a screenshot showing the same postcards.
- **WebKit soak** (`web/scripts/soak.ts`, iPhone 15 Pro profile): open and close the scrapbook 20 times and replay one finale. Memory and DOM count should stay flat compared with v0.2.2.
- **Playtest:** Brody first, then Player One. "Did the postcard make you smile? Did you find it in the Teahouse?"

### Vibe check
- **Girly:** washi tape, pastel postcards, a seed pouch with her own first flower on it, a moon stamp.
- **Chill / relaxing:** the scrapbook simply waits in the Teahouse. There's nothing to do and nothing to collect by a deadline. The finale gets about 3 s longer, and a tap hurries it along.
- **Fun:** six different stamps (the moon after dark), postcards that flip, keepsakes that wiggle and chime, and back-filled postcards waiting to be found.
- **Pacing:** at 2–3 Journey stones a day, a postcard arrives every 3–5 days. That's a meaningful unlock every few sessions, on top of the small delights inside the book.
- **Calm Contract:** no counts ("3 of 9"), no empty slots or outlines for places still ahead, and no badge or red dot; the only cue is the still, peeking corner. Keepsakes come only from the Road she's already on: never timed, never missable, never lost (back-fill, merge and backup all protect them). Words appear only inside the book, and all of them live in `strings.ts`. Sounds reuse in-key cues. Reduce Motion swaps every movement for a cross-fade.

### Decisions (Brody, 2026-11-03)
- The scrapbook spread, postcards, stamps and keepsakes are **drawn in the World style and judged at the
  try-it stop** (no Claude Design pass first).
- Places finished before this ships get a back-filled postcard with **a heart where the date would be**.
- Sky Palace's web keepsake is a little golden bell (the First Song cylinder joins it at Christmas).
- Blocked by PTL-177; `playtest` label.

## Activity

- 2026-11-02 21:48 · game-designer · created in Backlog
- 2026-11-02 21:48 · game-designer · comment: From the world bible (docs/game-design/world-bible.md), written after Brody: 'i really want this to feel like a journey, a magical world.'
- 2026-11-02 22:17 · claude · comment: Brody (2026-11-02): Quiet Play's place is the Teahouse.
- 2026-11-03 22:47 · claude · plan written
- 2026-11-03 22:47 · claude · status: Backlog → Awaiting Approval
- 2026-11-03 22:47 · claude · labels: +playtest
- 2026-11-03 22:47 · claude · blocked_by: +PTL-177
- 2026-11-03 22:49 · brody · comment: Brody (2026-11-03): 'approve all four' — plan approved in chat.
- 2026-11-03 22:49 · brody · status: Awaiting Approval → Ready for Development
- 2026-11-04 11:51 · claude · branch: none → feat/ptl-183-postcards-scrapbook
- 2026-11-04 11:51 · claude · comment: M1 round 2: build started (worktree builder, branch feat/ptl-183-postcards-scrapbook off staging c82fccb). PTL-178 builds after it (they share home.ts/play.ts).
- 2026-11-04 12:57 · claude · comment: Implemented on feat/ptl-183-postcards-scrapbook (…d72ee34): a scrapbook part of her save (one postcard per place — id, date, stamp, seen; pure logic in keepsakes.ts; written in the same save that moves the Journey on); back-filled heart postcards for places finished before this ships; the finale moment (card rises, stamp presses, postmark inks, slides off to the Teahouse, ~3.9 s, a tap hurries it); the Teahouse scrapbook (a peeking corner for an unseen card, one page per place, flip for Petal's line, keepsakes that wiggle and chime); six stamps + nine keepsakes in theme tokens, Moonlight versions; a How Petal works question. Web 180/180 (25 new); backup round-trip via Settings intact; merges cleanly with PTL-179 (merged tree 228/228); WebKit soak flat (DOM/listeners/animations), memory ~+1.6 MB per open then plateaus. Deviations: stamp on the picture side (visible press), finale ~3.9 s (Petal's line gets 0.5 s), a flip fallback for WebKit's backface quirk, soak variant kept in scratch. /code-review running.
- 2026-11-04 13:01 · claude · comment: /code-review (high, once): 10 findings, no crash/data-loss (focus lost on page turn; a close-animation race; the moon stamp ignoring the Sky setting; a hue-rotate filter on animated postcards; duplicates/cleanups). All being fixed on the branch now; full text in scratchpad review-PTL-183.md.
- 2026-11-04 17:31 · claude · comment: Code-review fixes (9f9edef): all 10 fixed — focus stays in the book across page turns (keyboard + VoiceOver); a pure bookLife() makes a closing book count as still there (back/Escape taken by the book; a close-up close finishes it first; it only un-inerts what it inerted); the moon stamp follows the sky she sees (skyFor/skyNow passed in, keepsakes stays pure); VoiceOver names the stamp, back-filled cards read 'with love'; no filters on animated cards (per-place tint classes from theme tokens; Isle art's brightness() faces → color-mix); ROAD_PLACES is the one Road order (index-by-index test); one esc/wait/play in dom.ts; Moonlight tokens from theme tokens; the page's postcard is a div role=button. Web 186/186 (keepsakes 31). Merges cleanly with PTL-179 (merged tree 234/234). Open design call for Brody: the Moonlight *theme* alone doesn't force the moon stamp (only the moonlit sky does), so she keeps all six stamps if she lives in Moonlight.
- 2026-11-04 17:31 · claude · status: Ready for Development → In Progress
- 2026-11-04 21:51 · claude · comment: M1 round 2: on the private test link with PTL-178/179/183/189 combined (throwaway try branch; 339/339 web tests ×6 runs after fixing a cross-file test leak — fade.test.ts left engine ambience running, fixed on PTL-189 f6e09ec; PTL-189's update check 31/31 on the combined build). https://preview.petal-bloom-1g8.pages.dev — her link unchanged (v0.2.2). Waiting for Brody's try-it.
- 2026-11-04 22:54 · brody · comment: Brody (try-it, 2026-11-04): 'i checked preview, its approved' — the M1 round-2 batch on the test link approved (= happy: finish and merge). Open choices kept as built.
- 2026-11-04 22:57 · claude · status: In Progress → QA
- 2026-11-04 23:00 · claude · comment: QA gate (M1 round 3, rebased onto staging 8a6b8b8 = PTL-179 merged; import clash in home.ts resolved): tracker valid · tk 13/13 · web 234/234 · typecheck · build · engine 92/92. Re-shot on the rebased build: the Dawn Garden finale postcard → Petal Steps named; the Teahouse; the scrapbook opening on the dated card (star stamp, postmark) + seed pouch — no console errors.
- 2026-11-04 23:00 · claude · status: QA → In Review
- 2026-11-04 23:00 · claude · comment: branch-review · feat/ptl-183-postcards-scrapbook @ d6b178d · no findings (20 files; no raw hex, no debug output; store.ts changes are additive — a sanitized + back-filled scrapbook, merge keeps every card from both copies; existing save fields untouched).
  Vibe check: girly · fun — a stamped postcard and a keepsake per place, a washi-tape scrapbook; no counts, slots or outlines (no checklist, no FOMO).
- 2026-11-04 23:00 · claude · status: In Review → Ready to Merge
- 2026-11-04 23:01 · claude · comment: merged to staging as 9e701ef (Brody's approval, M1 round 3). playtest: Brody felt it on the test link (standing in); Player One sees it at the next release.
- 2026-11-04 23:01 · claude · status: Ready to Merge → Done
