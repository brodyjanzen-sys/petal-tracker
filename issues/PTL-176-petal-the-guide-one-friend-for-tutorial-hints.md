---
id: PTL-176
title: "Petal, the guide: one friend for tutorial, hints and the Road"
status: Done
priority: urgent
project: web
milestone: M1 First Bloom
labels: [design, motion, delight, playtest]
assignee: art-director
estimate: 5
parent: null
blocked_by: [PTL-169]
branch: feat/ptl-176-petal-the-guide
created: 2026-11-02
updated: 2026-11-03
---

## User story

As Player One, I want one little friend — Petal — who greets me, helps me when I'm stuck and travels the Road with me, so the world feels alive and I'm never alone in it.

## Acceptance criteria

- [x] Petal per world-bible §2: orb + petal-wings + curled petal-tuft, asymmetric wing flutter, plum glance-dots, wink, blush; gold at dawn, brighter at night
- [x] The same creature is the hint firefly (builds on PTL-169's firefly — restyle, don't rebuild), the tutorial voice (PTL-172) and the Road companion (hops ahead stone to stone, glances back, waits)
- [x] One-liners (≤ 6 words, skippable; at most one per Isle visit, never over a board) on arrival ("Shall we go on?"), finale ("Oh — it's singing!"), return after 2+ days away ("You're back!"), bedtime ("Goodnight, {name}." once a night, after a late bloom); voice = two harmonized notes
- [x] Bedtime: 23:00–05:00 it naps on the Isle — on its stone until PTL-177 adds the notebook, then on the notebook; a tap wakes it with a yawn of motes (the hint button's Petal never sleeps)
- [x] Reduce Motion: fades instead of flies

## QA test points

- Chrome screenshots: idle in button, flying with trail, nudge circle, constellation threads, bow, sleepy; no console errors.
- Vibe: fun · girly — it should feel like a friend

_Plan via /ticket-plan._

## Plan

### Approach
The firefly she already knows grows into **Petal**, the character on the "Petal — World" guide
sheet — one friend who helps on the board, speaks in the tutorial and travels the Road with her.
A **restyle, not a rebuild**: `fireflyBody()` is the single drawing used in six places (hint button,
tutorial, Isle path, help cards, tip bubbles, Journey badge), so redrawing it updates them all.

1. **The body** (per Guide.dc.html): radial-gradient core (warm white centre → petal-gold) inside a
   lavender halo; two translucent petal wings (blush → peach, 1 px light rim), left a touch larger;
   the curled pink petal-tuft on top so it reads as a flower-spirit down to 16 px. Gradients live
   once in a shared `<defs>` in `index.html` with stop colours from CSS variables, so Dawn/Moonlight
   switch automatically (night: brighter core, larger lilac halo, moonlit wings).
2. **Expressions as classes** on the body: `look` (two plum dots fade in, then out), `wink`, `blush`,
   `cheer` (one loop-de-loop), `sleepy` (drifts lower, dims, closed-eye arcs, slow motes). Wings
   flutter in short bursts, then glide; slow bob. CSS animations only — no per-frame custom
   properties, no animated blur (PTL-188 lessons).
3. **Hints** keep today's choreography (nudge circle → constellation threads → answer dip, or a bow
   on "let me try"); Petal now `look`s at the cells it shows and `blush`es when the answer blooms.
   During play Petal stays in its button unless asked — it cheers only at the puzzle's bloom.
4. **Road companion** (`world.ts`/`home.ts`): hops to the next stone (chime in the current chord, as
   now), turns and glances back at her, waits bobbing; cheers when a place is restored.
5. **Words, rarely** — ≤ 6 words, one at a time, tap to dismiss (the existing tip bubble), only on the
   Isle, never over the board or a sheet, at most one per Isle visit:
   - back after ≥ 2 calendar days away → "You're back!"
   - a place restored (chapter finale) → "Oh — it's singing!"
   - the next place named → "Shall we go on?"
   - after her first bloom between 23:00 and 05:00 → "Goodnight, {name}." (once a night)
6. **Bedtime**: 23:00–05:00 Petal naps on its stone on the Isle; a tap wakes it with a yawn of motes
   and it stays awake for the visit. No line on opening late — never a "go to bed" nag. The hint
   button's Petal never sleeps (help is always there).
7. **Voice**: two soft `texture` notes from the current chord via the harmonizer — a rising pair for
   hello/look, a falling pair for goodnight. Never words in audio.
8. **Reduce Motion**: no flight — fades out and in at the target (Isle hops included); cheer becomes
   a soft glow pulse; sleepy is static.

### Files / areas
- `web/src/ui/firefly.ts` — new body markup + expression API (look/wink/blush/cheer/sleepy)
- `web/src/index.html` — shared gradient `<defs>`
- `web/src/styles.css` — body, wing burst/glide, expressions, Dawn/Moonlight `--ff-*` colours (world-bible §2), Reduce Motion
- `web/src/ui/world.ts`, `web/src/ui/home.ts` — glance-back, place-restored cheer, nap/wake, the lines
- `web/src/ui/play.ts`, `web/src/ui/tutorial.ts`, `web/src/ui/guide.ts` — hints, tutorial lines and tips use the expressions + voice
- `web/src/audio/engine.ts` — `petalVoice('up' | 'down')`, two chord tones on the texture instrument
- `web/src/strings.ts` — Petal's lines
- `web/src/store.ts` — additive `lastOpened` + `petalSaid` (once-a-night bookkeeping); sanitize defaults them so existing saves load untouched
- `web/test/petal.test.ts` — new

### Design source
`design/handoffs/2026-11-02-petal-world-v0/Guide.dc.html` (+ world-bible §2). Approving this plan
approves that artboard as the source. **Deviation:** the sheet has Petal napping on its notebook;
the notebook arrives with PTL-177, so until then it naps on its stone and moves to the notebook there.
**Out of scope:** cheering per house/digit during play (Brody found the Rush streak distracting);
Petal hatching from the start-screen bud (possible new ticket); the full arrival vignette (PTL-180/181).

### Non-code steps
Brody: try it on the preview link, then Player One plays it (playtest). Her link only on "release".

### Branch
`feat/ptl-176-petal-the-guide`, from `staging`, squash-merged back into `staging`.

### QA
- **Unit (`bun test`)**: every Petal line ≤ 6 words; line picker (≥ 2 days away; 23:00–05:00 window;
  goodnight once a night; max one per visit); `petalVoice` notes are tones of the current chord;
  store sanitize keeps a v0.2.2 save intact and defaults the new fields.
- **Gate**: `scripts/tk validate`, tk tests, web `bun test`, `bun run typecheck`, `bun run build`, engine tests.
- **Screenshots (Chrome, 375×812, each Read and compared with Guide.dc.html)**: idle in the hint
  button (Dawn + Moonlight); flying with trail; nudge circle; constellation threads with `look`;
  answer hover; bow; cheer at the bloom; glance-back on the Road; napping (clock faked to 23:30) and
  waking; each line's bubble; the 16 px Journey badge and tip bubble; Reduce Motion fades.
- **WebKit soak** (`web/scripts/soak.ts`, iPhone 15 Pro profile): CPU and memory no worse than the
  v0.2.2 baseline (web 32% / GPU 45%).
- **Playtest** (label set): Brody on his phone via the preview link, then Player One —
  "does Petal feel like a little friend?"

### Vibe check
- **Fun · girly**: a friend, not an icon.
- **Chill**: words rare, never over the board, never blocking.
- **Relaxing**: the night nap is cozy.
- **Calm risk**: a sleepy Petal must never read as "go to bed" — no line on a late open, only one
  goodnight after a late bloom; the hint Petal never sleeps.

## Activity

- 2026-11-02 21:48 · game-designer · created in Backlog
- 2026-11-02 21:48 · game-designer · blocked_by: +PTL-169
- 2026-11-02 21:48 · game-designer · comment: From the world bible (docs/game-design/world-bible.md), written after Brody: 'i really want this to feel like a journey, a magical world.'
- 2026-11-02 21:57 · art-director · comment: v0 mockups: Claude Design 'Petal — World' https://claude.ai/artifact/TfM8mXc4vpcJTfiFqgdoxY (handoff design/handoffs/2026-11-02-petal-world-v0/, exploration — not yet approved).
- 2026-11-02 22:17 · claude · comment: Brody (2026-11-02): the guide's name is Petal.
- 2026-11-03 19:14 · claude · plan written
- 2026-11-03 19:14 · claude · status: Backlog → Awaiting Approval
- 2026-11-03 19:17 · brody · comment: Brody (2026-11-03): 'approve both' — plan approved, incl. the World v0 artboards it names as design source.
- 2026-11-03 19:17 · brody · status: Awaiting Approval → Ready for Development
- 2026-11-03 19:17 · claude · branch: none → feat/ptl-176-petal-the-guide
- 2026-11-03 19:17 · claude · status: Ready for Development → In Progress
- 2026-11-03 19:47 · claude · comment: Built on feat/ptl-176-petal-the-guide: 8c4d69a (Petal body from Guide.dc.html, expressions, hints/tutorial/Road/tips, rare lines, bedtime nap, two-note voice, additive save field) + ed93a5e (review fixes). /code-review (medium): 10 findings, all fixed — (1) Petal's tap circle covered the current stone's top half → awake-Petal taps now play the stone, only a sleepy Petal takes the tap; (2) a dropped line used up the visit + lost Goodnight → dropped lines release the visit, Goodnight scoped to the same night; (3) iOS restore straight onto a board lost 'You're back!' → decided at launch, said on first Isle visit; (4) tutorial stacked an extra petal note → voice only; (5) hint look could stick when Petal never left the button; (6) journey/finale lines could land on the zoomed-out Isle → path-only; (7) quick app switches reset the once-per-visit limit → only 10+ min away is a new visit, lastSeen saved immediately on hide; (8) three always-on SVG peek animations → one 14 s timer toggling short classes; (9/10) duplicated line/arrived logic → speakLine()/wentOn() helpers. Verified in Chrome: stone tap opens the board; restored launch → 'You're back!' on return to the Isle; late bloom → 'Goodnight, Rose.' once (memory goodnight=2026-11-03); finale 'Oh — it's singing!'; nap/yawn/wake; Reduce Motion fades; no console errors. web tests 138/138, typecheck clean. Full review text: scratchpad review/ptl-176-code-review.txt.
- 2026-11-03 19:55 · claude · comment: Soak (WebKit, iPhone 15 Pro profile, 3 min Journey play, back to back on the same machine): v0.2.2 webCPU 34% / gpuCPU 68%, memory 188→415 MB; PTL-176 33% / 64%, 188→422 MB — no regression (memory growth is the known open issue from PTL-188). Isle idle: 11% / 27%, flat. Published to the test link only (https://preview.petal-bloom-1g8.pages.dev, app-vj20hnua.js); her link unchanged (v0.2.2, app-3vl7oaiw.js). Waiting for Brody to try it.
- 2026-11-03 19:59 · claude · status: In Progress → QA
- 2026-11-03 20:00 · claude · comment: QA gate (2026-11-03) green on feat/ptl-176-petal-the-guide @ 23f5892: tracker valid · tk tests 13/13 · web 138/138 · typecheck clean · build ok · SudokuEngine 92/92 (check-calm.sh not yet present — PTL-7). QA points: Chrome screenshots read for idle in button (Dawn + Moonlight), flying with trail, nudge circle, constellation threads with look, answer dip/blush, bow, bloom cheer, Road glance-back, finale line, nap → yawn → awake, each line bubble, 16 px badge, Reduce Motion fade; no console errors. Brody tried it on the test link (re-ran /ticket-work).
- 2026-11-03 20:00 · claude · status: QA → In Review
- 2026-11-03 20:00 · claude · comment: branch-review · feat/ptl-176-petal-the-guide @ 23f5892 · 2 findings
  [LOW] web/src/styles.css:339 + :554 — at night the docked hint Petal's halo never grows: `.guide.docked .ff-halo` runs pgBreath, whose keyframes set transform:scale(.93–1.06) and override the Moonlight rule `transform:scale(1.22)` (world-bible §2: halo larger at night). Fix: a --ff-hs scale variable (1 → 1.22 in Moonlight) used by the base rule, pgBreath and the stir rule.
  [LOW] web/src/styles.css:340 — the wing rim is a raw `stroke:#fff` in feature styles, not a theme token (Design Values). Fix: --ff-rim token in :root (Dawn + Moonlight) and use var(--ff-rim).
  Vibe check: girly · chill · fun — a small friend who looks, winks and naps; words rare, never on the board, the voice always in key; the night nap is cozy and nothing reads as "go to bed".
- 2026-11-03 20:02 · claude · comment: branch-review findings fixed in 4257c46: Moonlight halo now grows in the hint button too (--ff-hs, verified close-up Dawn vs Moonlight), wing rim from the --ff-rim token. Gate re-run: web 138/138, typecheck clean, build ok. Acceptance ticked; bedtime line updated to what shipped (naps on its stone until PTL-177's notebook). Test link refreshed to the final branch; her link unchanged (v0.2.2). Out-of-scope idea filed: PTL-192 (Petal is born from the start-screen bud, Backlog).
- 2026-11-03 20:02 · claude · status: In Review → Ready to Merge
- 2026-11-03 20:10 · claude · comment: merged to staging as 5ec47c3 (squash of 8c4d69a, ed93a5e, 23f5892, 4257c46); gate re-run on the tip green: tracker valid · tk 13/13 · web 138/138 · typecheck clean · build ok · SudokuEngine 92/92. Playtest: Brody tried it on the test link (standing in); Player One meets Petal at the next release. Branch deleted.
- 2026-11-03 20:10 · claude · status: Ready to Merge → Done
