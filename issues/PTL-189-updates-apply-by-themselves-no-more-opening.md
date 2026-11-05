---
id: PTL-189
title: "Updates apply by themselves (no more opening twice)"
status: Done
priority: high
project: web
milestone: M1 First Bloom
labels: [ux, infra, playtest]
assignee: ios-engineer
estimate: 2
parent: null
blocked_by: [PTL-177]
branch: feat/ptl-189-updates-apply-themselves
created: 2026-11-02
updated: 2026-11-04
---

## User story

As Player One, I want new versions of Petal to just appear — without having to close and reopen it twice.

## Acceptance criteria

- [x] When a new version has downloaded, Petal switches to it at a gentle moment (on the Isle, or right after a bloom — never mid-thought on a board), preserving her exact place via the resume-on-restart logic
- [x] A soft cue from Petal the guide ("Something new arrived!", once, on the Isle) — no blocking dialog
- [x] Works offline (no update → nothing happens); never loops
- [x] As built: taps are held while the switch is committed; a switch never reloads over a board or a sheet; the handoff survives a suspended iPhone; old pages keep their files until no page runs them; a missed 'Something new arrived!' waits for her next Isle moment

## QA test points

- Chrome: deploy v-next to the preview link while a v-current tab is open → switches at the next safe moment, resumes the board; no reload loop.
- Vibe: chill

## Plan

### Approach
**Why she has to open it twice today:** Petal keeps a copy of itself on her phone so it opens
instantly and works offline. The phone only notices a new version *while she is using the old one*.
It downloads the new copy quietly but keeps showing the old one until the app next starts from
scratch. On an iPhone, "opening" Petal often just wakes the copy that's already running, so a new
version can sit there unseen for a long time.

**The fix:** once the new version has fully downloaded, Petal waits for a quiet moment and switches
itself over. A soft wash of sky colour rises, the screen blinks, and she's back exactly where she
was, now on the new version. There's nothing to tap and no message, and it never happens on a board.

1. **Check while she's in the app.** Look for a new version when Petal comes back to the front (at
   most every 5 min) and every 30 min while it's open. Each check is one tiny request; offline it
   fails silently.
2. **Download first, switch later.** The new version downloads completely and then *waits*. Today
   it takes over at once, which can mix old and new. It switches only when Petal asks, so we pick
   the moment. And because everything is already on her phone by then, a switch works offline too.
3. **A quiet moment.** Never on a board, and never during a glide, a sheet, the tutorial, one of
   Petal's lines or a close-up. The switch happens at one of these moments:

   | Moment | What she notices |
   |---|---|
   | "touch to bloom", before she touches | a soft blink |
   | On the Isle before her first touch since opening (no sound has started yet) | a soft blink |
   | She leaves the app while on the Isle | nothing. She comes back to the new version |
   | On the Isle, untouched for 8 s. For example right after a bloom, once the world has answered | the music fades out over a second while the sky-coloured wash rises; the wash then falls away on the new version |

   The 8-second count only applies to a short pause after she was doing something. If she has sat
   still for more than a minute she's probably listening to the music, so we don't stop it. We wait
   until she leaves the app or pauses again. Switches only happen on the whole Isle or the Journey
   path, the two places resume can put her back exactly. A touch, a key press or VoiceOver moving
   between items all count as activity.
4. **Her touch always wins.** If she touches while the wash is rising, the switch is cancelled and
   her tap still does what she meant. We try again at the next pause.
5. **Exactly where she was.** Before switching we save her progress, refresh the resume record
   (PTL-188, so its 30-minute window can't run out) and leave a small note for the new version: her
   colour theme, so the wash doesn't flicker, and whether "You're back!" was still due. The new
   version opens under the same wash, puts her back on the Isle or the Journey path, and fades the
   wash away. Her boards are saved on every move and aren't touched.
6. **Sound.** An iPhone only lets a freshly opened page play sound after a touch. So after a switch
   the Isle is quiet until her next touch. Then the music fades back in with its first-touch shimmer,
   the same as after an iOS restart today. That's why the in-app switch only happens in a short
   pause, and why the music fades out instead of cutting.
7. **Optional cue from Petal.** At her first Isle moment after a switch, Petal says **"Something new
   arrived!"** (3 words). It follows Petal's rarity rules: only on the Isle, it is that visit's one
   line, if she has already moved on it stays owed and comes at her next Isle moment (as built: a dropped line is never lost), there's nothing at bedtime, and "You're back!"
   wins if both are due. It also explains the quiet: a touch brings the music back.
8. **No loops and no getting stuck.**
   - The page reloads only when the new version took over *because we asked* (or another tab did),
     and at most once per page.
   - The very first install never reloads.
   - At most one automatic switch every 10 minutes, even if the host misbehaves.
   - If a switch hasn't finished within 4 s, the wash falls, the music returns and we try later.
   - Offline, no new version is found, so nothing happens.
9. **Two fixes in the same code.**
   - (a) Each version only ever shows its own front page. Today the old version can save the new
     front page into its own copy. If the new download is then interrupted, opening Petal offline
     could show a blank screen.
   - (b) A new version is detected whenever *any* file changes. Today a change to only an icon or
     the manifest would never reach her.
10. **App health** (long-press the version in Settings) gets an "updated" entry showing old → new,
    so a switch is never mistaken for a crash restart.

**One last time the old way:** the release that carries this fix still arrives the old way, because
the version on her phone doesn't know how to switch yet. Every release after that applies itself.

### Files / areas
- `web/scripts/sw.template.js`: the new version waits instead of taking over; a "skip-waiting"
  message switches it on; each version serves only its own front page (no background shell refresh);
  it downloads its files with fresh requests
- `web/scripts/build.ts`: the version is worked out from every file's contents
- `web/src/updates.ts` (new):
  - registration (moved from `main.ts`)
  - finding a waiting version (`registration.waiting`; `updatefound` → `installed`)
  - checks on return to the front and every 30 min
  - the quiet-moment rules, as pure tested functions; checked once a second, and only while a new
    version is waiting
  - the switch (wash and fade → skip-waiting → `controllerchange` → one reload)
  - the guards, the handoff note, and the `__petal.updates` QA hook
- `web/src/main.ts`: `initUpdates()` with its hooks (where she is; save and resume before switching).
  On start-up it reads the handoff note: the wash fades away and Petal's line is due
- `web/src/ui/home.ts`: `atRest()` (not gliding; on the whole Isle or the Journey path)
- `web/src/petal.ts`, `web/src/ui/petalLife.ts`: the "bloomed" line on the `open` moment; a pending
  "You're back!" carries across the switch
- `web/src/audio/engine.ts`: fade the whole mix out over about 1 s, and back in if the switch is
  cancelled
- `web/src/diag.ts`: an `updated` event for App health
- `web/src/index.html`: the wash element; the head script starts the page under the wash, in her
  theme, after a switch
- `web/src/styles.css`: the wash
- `web/src/strings.ts`: `petal.bloomed`
- `web/test/updates.test.ts`, `web/test/sw.test.ts` (new); `web/test/petal.test.ts`
- `web/scripts/update-check.ts` (new): a QA harness like `soak.ts`, not part of the app
- `web/README.md`, the "Deploying" section: how updates arrive now, and the one-last-time note

### Design source
None. There's no new art.
- **The wash** is the sky gradient (`--sky-top` → `--sky-bottom`). It only changes opacity: no
  movement and no blur (PTL-188 performance rules). With Reduce Motion it's a 0.15 s cross-fade.
- **Petal's line** "Something new arrived!" lives in `S.petal.arrived` in `web/src/strings.ts`. It
  shows in the existing bubble with Petal's two-note voice.
- **VoiceOver** reads the line through the bubble's polite live region. The wash is hidden from
  VoiceOver.

### Non-code steps
- **Brody tries it on the preview link** (on his Android). This needs two deploys, which I do:
  1. The branch build. It arrives the old way, once.
  2. A "next" copy, deployed while he's in the app.

  What to try: be on a board when I say "deployed", and nothing should happen. Finish the puzzle or
  step back to the Isle and leave it alone for a few seconds. You should get a soft blink, Petal
  says "Something new arrived!" and the board you left is untouched. A tap brings the music back.
- **Label `playtest`**, because the wash and the music fade are feel. The real test is her iPhone at
  the *next* release after the one that ships this: does the update just appear? App health will
  show the "updated" entry.
- **Devlog:** what changed, plus the one-last-time note.

### Branch
`feat/ptl-189-gentle-updates`, branched from `staging` after PTL-177 lands (both tickets touch
`main.ts`, `home.ts`, `styles.css` and `strings.ts`), and squash-merged back into `staging`.

### QA
- **Unit tests (`bun test`)**
  - `web/test/updates.test.ts` (new):
    - The quiet-moment rules as a truth table:
      - "touch to bloom", untouched → switch now
      - Isle, untouched since opening → switch now
      - leaving the app while on the Isle → switch now
      - Isle idle 8–60 s → gentle switch
      - idle 3 s → wait
      - idle 5 min (listening) → wait
      - on a board, in the garden, in a sheet, during the tutorial, while Petal's bubble is up,
        mid-glide or in a close-up → wait, even when the app is hidden
      - tutorial not finished → only the "touch to bloom" moment counts
      - no new version → wait
      - switched less than 10 min ago → wait
    - The reload guard:
      - first install (no earlier controller) → no reload
      - the switch we asked for → exactly one reload
      - a second `controllerchange` → no second reload
      - another tab's switch → reload at the next quiet moment
    - The handoff note: written before the switch, read once, ignored after 60 s, carries her
      theme and "back".
  - `web/test/sw.test.ts` (new) runs the generated `sw.js` in a fake worker scope:
    - install downloads every file with fresh requests and does **not** take over by itself
    - the skip-waiting message → it takes over
    - activate deletes only older Petal caches
    - a navigation is served from this version's own copy and never writes into it
    - an offline navigation still opens
    - non-GET requests and other origins are ignored
  - Build: identical files give an identical version; changing any file's bytes changes it.
  - `web/test/petal.test.ts`: "bloomed" after a switch; "back" wins; nothing at bedtime; ≤ 6 words;
    not repeated on the next open.
  - All existing web tests still pass.
- **Gate:** `scripts/tk validate`, tk tests, web `bun test`, `bun run typecheck`, `bun run build`,
  engine tests.
- **Local Chrome check** with `web/scripts/update-check.ts`: Playwright Chromium at 390×844, run
  from a scratch folder like `soak.ts`. Its local server serves v-current, can swap to v-next (the
  same build plus a marker) and can go offline.
  1. On a board when v-next lands, then 60 s of play and idle → no reload, still v-current.
  2. Solve it (`fillAlmost()`), then back on the Isle after the world answers → exactly one switch
     within about 15 s. Check:
     - the marker reads "next"
     - same place (the Journey path)
     - an unfinished Quiet Play board is byte-identical in the save
     - App health shows "updated" and no restart
     - no console errors
  3. Two more minutes → still one reload, and nothing waiting (no loop).
  4. Offline (server stopped) → an update check does nothing: no reload, no errors, and a board
     still opens.
  5. Edge cases:
     - "touch to bloom" untouched → instant switch
     - very first visit → no reload
     - a touch during the wash → switch cancelled, her tap goes through, it switches at the next
       pause
     - leaving the app (simulated hidden) while on the Isle → it switches
  6. The same flow in Playwright WebKit, the closest stand-in for her iPhone, if it allows service
     workers. Noted either way.
- **Screenshots** (each one Read and checked):
  - the Isle under the wash mid-switch, in Dawn and Moonlight
  - the Isle afterwards with Petal's line
  - Reduce Motion
- **Live preview check** (the ticket's QA point):
  1. Deploy the branch build to preview and open it in Chrome.
  2. Start a board, then deploy the v-next copy → it stays on the board.
  3. Go back to the Isle → it switches once and resumes.
  4. DevTools › Application → one active worker, none waiting; the console is clean.
  5. Finally, redeploy the plain branch build.
- **Playtest:** Brody on Android via the preview link first, then Player One at the next release.

### Vibe check
- **Chill:** no "Update available" banner, no button, no waiting, never on a board.
- **Relaxing:** a soft wash. The music fades instead of cutting and comes back softly at her touch.
- **Fun / girly:** "Something new arrived!" Each update arrives like a little gift from the Isle.
- **Calm Contract risks:**
  1. *The quiet after a switch* (an iPhone needs a touch to start sound). The in-app switch only
     happens in a short pause after she was active, never while she's been listening, and the music
     fades out. Petal's line invites the touch that brings it back.
  2. *Losing her place.* We save and refresh resume first, never switch on a board, and the tests
     compare her save byte for byte.
  3. *A reload loop.* Covered by the guards, the 10-minute limit and the harness's 2-minute watch.
  4. *Offline.* Nothing happens.
  5. *Attention.* Nothing ever asks for it: no notification, badge or dialog.

### Decisions (Brody, 2026-11-03)
- Petal says one line after an update: **"Something new arrived!"** (not "bloomed", so she doesn't go
  looking for a new flower). The ticket's acceptance wording follows.
- The switch moments are as above, including the short idle pause on the Isle (the music returns on
  her next touch). Changeable at plan approval.

## Activity

- 2026-11-02 23:27 · claude · created in Todo
- 2026-11-02 23:27 · claude · comment: Brody (2026-11-02): 'open twice?' — the service worker serves the cached shell first; updates land on the second open. Now that resume-on-restart exists (PTL-188), an automatic switch at a safe moment can be seamless.
- 2026-11-03 22:47 · claude · plan written
- 2026-11-03 22:47 · claude · status: Todo → Awaiting Approval
- 2026-11-03 22:47 · claude · labels: +playtest
- 2026-11-03 22:47 · claude · blocked_by: +PTL-177
- 2026-11-03 22:49 · brody · comment: Brody (2026-11-03): 'approve all four' — plan approved in chat.
- 2026-11-03 22:49 · brody · status: Awaiting Approval → Ready for Development
- 2026-11-03 23:51 · claude · branch: none → feat/ptl-189-updates-apply-themselves
- 2026-11-03 23:51 · claude · comment: M1 round 2: build started (worktree builder, branch feat/ptl-189-updates-apply-themselves off staging c82fccb).
- 2026-11-04 08:19 · claude · comment: Implemented on feat/ptl-189-updates-apply-themselves (5112bf4…7978acd): the new version downloads fully, waits, and takes over at a quiet moment (never on a board, a glide, a sheet, a close-up or a bubble); the sky wash + 1 s music fade; resume puts her back exactly; 'Something new arrived!' once; no loops (first install never reloads, one reload per page, one switch per 10 min, 4 s fail-safe); fixes: each version serves only its own copy, the version follows every file. Web 204/204; update-check harness 19/19 in Chromium and WebKit. /code-review (high, once): 8 findings (2 HIGH: taps through the wash while the switch is committed; a hide-time switch on a suspended iPhone page) — being fixed now; full text in scratchpad review-PTL-189.md.
- 2026-11-04 12:33 · claude · comment: Code-review fixes (901f0d7): all 7 fixed — once the switch commits the wash holds every touch/click/key and the reload re-checks where she is (on a board or a sheet → no reload, the wash falls, it waits for the next quiet moment); the handoff note is keyed to the build that reads it (survives a suspended iPhone), skip-waiting is re-asked on return with a 1.5 s fail-safe; the worker keeps older copies until no open page runs them (an old page never loses its files); 'Something new arrived!' stays owed until actually shown; one long-lived fader node is the only writer of the fade; the head script's rules are injected from updates.ts; dead afterOpen removed. Web 231/231; each fix's tests fail with that fix reverted. update-check harness 31/31 in Chromium and WebKit (new: held, heldboard, suspend, resume, late). Plan deviation to record at merge: 'Something new arrived!' now waits for her next Isle moment instead of being let go if she has moved on.
- 2026-11-04 12:33 · claude · status: Ready for Development → In Progress
- 2026-11-04 21:51 · claude · comment: M1 round 2: on the private test link with PTL-178/179/183/189 combined (throwaway try branch; 339/339 web tests ×6 runs after fixing a cross-file test leak — fade.test.ts left engine ambience running, fixed on PTL-189 f6e09ec; PTL-189's update check 31/31 on the combined build). https://preview.petal-bloom-1g8.pages.dev — her link unchanged (v0.2.2). Waiting for Brody's try-it.
- 2026-11-04 22:54 · brody · comment: Brody (try-it, 2026-11-04): 'i checked preview, its approved' — the M1 round-2 batch on the test link approved (= happy: finish and merge). Open choices kept as built.
- 2026-11-04 23:01 · claude · status: In Progress → QA
- 2026-11-04 23:02 · claude · plan revised
- 2026-11-04 23:02 · claude · comment: Plan rewritten in place (as built): 'Something new arrived!' stays owed until shown and comes at her next Isle moment, instead of being let go if she has moved on (code-review finding 4).
- 2026-11-04 23:10 · claude · comment: QA gate (M1 round 3; staging merged into the branch once — 22b9ea6 — so the sound-code overlap with PTL-179 resolved against final code; two small clashes: main.ts imports, App health labels): tracker valid · tk 13/13 · web 310/310 · typecheck · build · engine 92/92 · update check 31/31 (Chromium) on this tip.
  branch-review · feat/ptl-189-updates-apply-themselves @ 22b9ea6 · no findings (21 files; no raw hex, no debug output, every word from S; the one reload is an injected, guarded dependency).
  Vibe check: chill — updates just appear, never mid-puzzle, under a soft sky wash with one line from Petal.
- 2026-11-04 23:10 · claude · status: QA → In Review
- 2026-11-04 23:10 · claude · status: In Review → Ready to Merge
- 2026-11-04 23:10 · claude · comment: merged to staging as 775f70a (Brody's approval, M1 round 3). Release note: the release that carries this still arrives the old way once; after that updates apply themselves. playtest: Brody stands in via the test link; the real test is her iPhone at the release after next.
- 2026-11-04 23:10 · claude · status: Ready to Merge → Done
