---
id: PTL-167
title: "Review the kickoff code (tk, SudokuEngine) — merged before review"
status: QA
priority: high
project: foundations
milestone: M1 First Bloom
labels: [infra]
assignee: qa-playtester
estimate: 3
parent: null
blocked_by: [PTL-7]
branch: milestone/foundations-m1
created: 2026-11-02
updated: 2026-12-18
---

## User story

As Brody, I want the code that landed at kickoff reviewed properly, because it was merged on my say-so before the usual /code-review pass ran.

## Acceptance criteria

- [ ] `/code-review` run once over `tools/tk` and `Packages/SudokuEngine`, and `/security-review` over `tk serve`'s local HTTP endpoints. The finished web app is out of scope (decided 2026-12-18: any fix there would mean a release to her phone)
- [ ] Every finding fixed on a ticket branch, or consciously scoped out into a new ticket
- [ ] Findings summary recorded on this ticket

## QA test points

- After fixes: `bash scripts/qa.sh` green (it runs `swift-test.sh` and `bun test tools/tk`).
- Vibe: chill — no surprises later

## Plan

**Milestone:** M1 First Bloom, ticket 3. Blocked by PTL-7 (fixes go through the new gate).

**Approach.** `/code-review` over `tools/tk` and `Packages/SudokuEngine` (about 5,800 lines, as they stand on the milestone branch), plus `/security-review` of `tk serve` (the local board on 127.0.0.1 that writes the tracker). The finished web app is out of scope (decided in planning). Each finding: fixed in this milestone when small, with a test that fails before the fix; engine fixes keep the soundness property and never weaken a test; anything bigger becomes a Backlog ticket in the right project. A findings summary (fixed / ticketed / dismissed with reason) goes on this ticket.

**Touches:** `tools/tk/`, `Packages/SudokuEngine/`, only where findings land.
**Tests:** `bash scripts/qa.sh` green after the fixes; each fix's new test shown failing before and passing after.
**`playtest`:** no. **Calm risks:** none. **Vibe check:** chill, no surprises later from code nobody reviewed.

Part of the foundations master plan: tracker/plans/foundations.md

## Activity

- 2026-11-02 21:08 · claude · created in Todo
- 2026-12-18 16:48 · claude · milestone: M0 Seedling → M1 First Bloom
- 2026-12-18 16:48 · claude · blocked_by: +PTL-7
- 2026-12-18 16:48 · claude · title: "Review the kickoff code (tk, SudokuEngine, web) — merged before review" → "Review the kickoff code (tk, SudokuEngine) — merged before review"
- 2026-12-18 16:49 · claude · plan written
- 2026-12-18 16:49 · claude · status: Todo → Awaiting Approval
- 2026-12-18 16:49 · brody · status: Awaiting Approval → Ready for Development
- 2026-12-18 16:49 · brody · comment: approved in chat — master plan
- 2026-12-18 23:11 · claude · status: Ready for Development → In Progress
- 2026-12-18 23:11 · claude · branch: none → milestone/foundations-m1
- 2026-12-18 23:20 · claude · comment: Findings summary (/code-review over tools/tk + Packages/SudokuEngine; /security-review can't take a path, it only reviews a branch diff against origin/HEAD, so tk serve got a careful manual security read instead, which the code review's own security finding matched). Built on milestone/foundations-m1.
  Fixed (each with a test shown failing first, then passing):
  1. Engine: Grid("5️…") crashed on a decorated/keycap digit (asciiValue! = nil). Now throws .invalidCharacter. Test rejectsDecoratedDigits: crashed before, passes after; engine 93/93 incl. soundness. (49e90a0)
  2. tk serve: no Host check, so a DNS-rebound page could read /api/data (secret tickets too), read repo files and move issues. Now answers only on 127.0.0.1/localhost/[::1] at its own port. (9f4b963)
  3. tk serve: /repo/ served gitignored files, including App/Personal/Secrets.local.json. Now anything git ignores is 404 (tracker files ask the tracker's git). (9f4b963)
  4. tk serve: content-type check was includes('application/json'); now the exact type. Origin 'null' refused. (9f4b963)
  5. Markdown: a [link](…) inside a bare URL nested inside its href and could add an onmouseover attribute (stored XSS on the board). URL patterns no longer match stash placeholders. (2d5cd1b)
  6. tk plan / tk new --body-file: a section ending inside an unclosed code fence swallowed ## Activity on the next read. Fences are now closed on save. (2d5cd1b)
  Ticketed (Backlog, foundations): PTL-208, atomic takeover of a stale lock (a crash plus two simultaneous waiters can create duplicate ids; needs an atomic-steal protocol and a deterministic race test, too big for here). PTL-209, keep secret tickets out of the board page source and /api/data (changes how spoilers work, so it's Brody's call).
  Dismissed: none. bun test tools/tk 20/20.
- 2026-12-18 23:21 · claude · status: In Progress → QA
- 2026-12-18 23:21 · claude · comment: built on milestone/foundations-m1
