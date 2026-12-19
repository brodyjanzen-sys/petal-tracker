---
id: PTL-7
title: "QA gate & calm guard scripts"
status: In Progress
priority: high
project: foundations
milestone: M1 First Bloom
labels: [infra]
assignee: qa-playtester
estimate: 3
parent: null
blocked_by: [PTL-8, PTL-11]
branch: milestone/foundations-m1
created: 2026-11-02
updated: 2026-12-18
---

## User story

As Brody, I want one command that tells me whether a change is safe to merge — and that guards Petal's calm, minimal-text rules automatically — so that quality and tone never depend on someone remembering a checklist.

## Acceptance criteria

- [ ] `scripts/qa.sh` runs, in order: `scripts/tk validate`, `bun test tools/tk`, `scripts/swift-test.sh`, SwiftLint (errors fail, warnings show; one `.swiftlint.yml` tuned to our style), `scripts/app-test.sh` (`xcodebuild test`), `scripts/check-calm.sh`, and `cd web && bun run check` only when `web/` differs from `staging`. No formatter step
- [ ] Missing optional tools show as "skipped", never as failures; any real failure makes the script exit non-zero
- [ ] `scripts/check-calm.sh` fails on user-facing string literals (`Text`, `Label`, `Button`, …) missing from the committed String Catalog, and on `Text(verbatim:)`
- [ ] `scripts/check-calm.sh` fails on raw colours (`Color(red:…)`, hex literals, `Color.red`, `UIColor(…)`) outside the design-system package
- [ ] `scripts/check-calm.sh` fails on stress words ("Game Over", "Wrong!", "Hurry", "Time's up", "Failed", …) in app sources and strings
- [ ] An allowlist file lets intentional exceptions through, each with a reason
- [ ] `qa.sh` ends with a short summary (✓ / ✗ / skipped per step) and runs fast enough to use before every merge

## QA test points

- On a clean tree, `bash scripts/qa.sh` exits 0 with every step ✓ or skipped.
- A scratch `Text("Game Over")` makes `check-calm.sh` fail, naming the file and line.
- `Color(red: 1, green: 0, blue: 0)` outside the design-system package fails; inside it, passes.
- Breaking a tracker issue's status makes `qa.sh` fail at the `tk validate` step.
- With `swiftlint` missing from `PATH`, that step shows "skipped" and the script still passes.

## Plan

**Milestone:** M1 First Bloom, ticket 2. Blocked by PTL-8 (`app-test.sh`) and PTL-11 (snapshots run inside `swift-test.sh`).

**Approach.** As in the earlier plan, updated by the master plan's decisions.
- `scripts/qa.sh` runs in order: `scripts/tk validate` · `bun test tools/tk` · `scripts/swift-test.sh` · SwiftLint (errors fail, warnings shown) · `scripts/app-test.sh` · `scripts/check-calm.sh` · `cd web && bun run check` only when `web/` differs from `staging` (else "skipped: unchanged"). Missing optional tools are "skipped", never failures. Ends with a ✓ / ✗ / skipped line per step and the time taken; exits non-zero on any ✗.
- `.swiftlint.yml` tuned to our style: short maths identifiers (`r`, `c`, `d`, …) and the engine's type names allowed (460 of today's 488 errors), real-issue rules kept on. Excludes `.build`, `out`, `web`, generated files. Any remaining real errors in the engine are fixed, not silenced. No formatter step.
- `scripts/check-calm.sh` over `App/` and `Packages/` Swift sources and `.xcstrings`: user-facing literals in `Text` / `Label` / `Button` / `Toggle` / `.accessibilityLabel` must exist as keys in the committed String Catalog, and `Text(verbatim:)` fails; raw colours (`Color(red:…)`, hex literals, `Color.red` and other system colours, `UIColor(…)`) fail outside `Packages/PetalKit`; stress words ("Game Over", "Wrong!", "Hurry", "Time's up", "Failed", …) fail anywhere. `scripts/calm-allowlist.txt` holds `path:line  # reason` exceptions. Every failure names the file and line.
- `docs/Workflow.md` § The gate and `docs/local-dev.md` point at `qa.sh`.

**Touches:** `scripts/qa.sh`, `scripts/check-calm.sh`, `scripts/calm-allowlist.txt` (new), `.swiftlint.yml` (new), `docs/Workflow.md`, `docs/local-dev.md`; engine files only for real lint errors.
**Tests:** the five QA test points with scratch files on the branch (removed before the commit); `qa.sh` on a clean tree; the "skipped" path with `swiftlint` hidden from `PATH`.
**`playtest`:** no. **Calm risks:** none; this is the Calm Contract's guard. **Vibe check:** chill, harsh words and stray colours can't slip into her app.

Part of the foundations master plan: tracker/plans/foundations.md

## Activity

- 2026-11-02 19:38 · brody · created in Todo
- 2026-11-02 19:38 · qa-playtester · plan written
- 2026-11-02 19:46 · brody · milestone: QA gate → M0 Seedling
- 2026-12-18 16:48 · claude · milestone: M0 Seedling → M1 First Bloom
- 2026-12-18 16:48 · claude · blocked_by: +PTL-8 +PTL-11
- 2026-12-18 16:49 · claude · plan revised
- 2026-12-18 16:49 · claude · status: Todo → Awaiting Approval
- 2026-12-18 16:49 · brody · status: Awaiting Approval → Ready for Development
- 2026-12-18 16:49 · brody · comment: approved in chat — master plan
- 2026-12-18 23:01 · claude · status: Ready for Development → In Progress
- 2026-12-18 23:01 · claude · branch: none → milestone/foundations-m1
