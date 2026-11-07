---
id: PTL-201
title: "Rewind her Road once to Petal Steps' first stone at the big web release"
status: Todo
priority: high
project: web
milestone: M1 First Bloom
labels: [ux, infra, human, playtest]
assignee: ios-engineer
estimate: 2
parent: null
blocked_by: [PTL-180]
branch: null
created: 2026-11-07
updated: 2026-11-07
---

## User story

As Player One, when the isles bloom, I want my journey to pick up at the first stone of Petal Steps, so that I get to wake it from pale. Everything I've earned stays mine.

## Acceptance criteria

- [ ] Once only, the first time she opens the big web release:
  - if her Road is past Dawn Garden (Chapter 2 or later), it goes back to Petal Steps' first stone;
  - if she's still in Dawn Garden, nothing changes.
- [ ] Everything else stays: petals and Bloom level, garden flowers and calendar, unlocked songs and colours, her name and picture, settings, and Dawn Garden's postcard. Her Home Isle stays in full colour.
- [ ] Postcards for places from Petal Steps on come off, to be earned again with the real pictures. Petal's welcomes for those places come back.
- [ ] A half-finished Road board isn't lost: it becomes the board for Petal Steps' first stone, with her digits kept.
- [ ] It never runs twice:
  - not after a restart;
  - not when an older copy of the save merges in;
  - a new player is never touched.

  A backup from before the release, restored later, is rewound the same way.
- [ ] The first time she opens the Road afterwards, Petal Steps is all pale and PTL-195's arrival plays.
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

_No plan yet._

## Activity

- 2026-11-07 16:04 · claude · created in Todo
