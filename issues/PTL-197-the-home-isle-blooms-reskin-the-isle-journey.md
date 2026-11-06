---
id: PTL-197
title: "The Home Isle blooms: reskin the Isle, Journey, close-ups and dock in the Blossom Isles look"
status: Todo
priority: high
project: web
milestone: M1 First Bloom
labels: [design, ui, delight, playtest]
assignee: art-director
estimate: 8
parent: null
blocked_by: []
branch: null
created: 2026-11-05
updated: 2026-11-05
---

## User story

As Player One, I want my Isle to bloom into a flower floating in the sky — every place on a petal, my
picture at its golden heart — so that Petal feels like a world of its own, soft and pretty every time I
open it.

## Acceptance criteria

- [ ] The Home Isle is drawn in the **Blossom Isles** look from the approved mockups (Claude Design "Petal —
      Blossom Isles", Brody approved 2026-11-05): a five-petal cherry-blossom isle on a cloud, the bell tower
      with its tulip-bud dome, the flower-arch Gate, the leaf bridge and dew stream, fairy lights on the rims;
      the Sunlit Spot (buttercup isle), Teahouse (bellflower roof), music box and Garden beds where they are today
- [ ] The Heart Bloom grows from the flower's golden heart (today's growing Heart Bloom, moved and recoloured);
      with no picture set it shows a golden heart, never a silhouette
- [ ] The nine Dawn Garden stones circle the heart like a necklace; the Journey glide, Petal's flights, perches
      and notebook nap all still work
- [ ] Pale → colour restoration (PTL-179) works on the new drawing: first open is pearly pale with what she can
      tap in colour; each beat wakes its part; the Gate's colour arrives with the ninth stone
- [ ] Moonlight: the night Isle per the mockup (indigo sky, moon, warm windows, lanterns)
- [ ] The Sunlit Spot and Teahouse close-ups redrawn in Blossom (same buttons, same places to tap)
- [ ] The dock: Blossom buttons and the new winding-trail Journey icon; the lit Journey dots in the darker,
      readable gold; the dots count the current place's stones
- [ ] The Road onward shows on Home once Dawn Garden's Gate has opened
- [ ] The puzzle board and its sky are unchanged
- [ ] Every colour is a `bloom-` token (design system v8) in `styles.css` with its pale twin; no hex in the art
- [ ] Light on her iPhone: no SVG filters or animated blur; shape and animation counts no higher than today's Isle

## QA test points

- Screenshots (WebKit, iPhone size) read against the mockups: Home in colour, first open (pale), mid-restore
  (beat 5), Moonlight; the Journey glide in and out; the Sunlit Spot and Teahouse close-ups; the dock in both
  themes; the Heart Bloom with and without her picture.
- Tests: places / stones / perches, the restore beats on the new art, Journey dots, Road visibility,
  strings, no-filter + shape-count budget; the WebKit soak (variants D, G, H) with no memory growth.
- Calm check (`check-calm.sh`), Reduce Motion paths, no console errors.
- Device playtest: Brody tries it on the test link, then on her phone after a release.

## Vibe check
Girly (sakura, gold, lilac) · chill (soft gradients, open sky) · relaxing (slow light, nothing new to learn —
every place stays where she knows it) · fun (the tulip-dome tower, the leaf bridge, Petal napping). Calm risk:
a big visual change for her — mitigated by keeping every place and tap where it is today.

## Plan

_No plan yet._

## Activity

- 2026-11-05 21:36 · claude · created in Todo
- 2026-11-05 21:37 · brody · comment: Brody approved the Blossom Isles mockups in chat (2026-11-05): canvas 'Petal — Blossom Isles' https://claude.ai/artifact/TNJREWSML1PZSiYZ8tZAdX (v2) and Petal Steps in Blossom https://claude.ai/artifact/MTx61uQDVSwW6GPpDdwYbP (v9), plus the five reskin calls: Journey dots count the current place's stones; the puzzle board and its sky stay unchanged; the Road onward shows on Home once Dawn Garden's Gate opens; keep today's growing Heart Bloom, moved to the golden heart and recoloured; no picture → a golden heart, never a silhouette. Also the winding-trail Journey icon.
