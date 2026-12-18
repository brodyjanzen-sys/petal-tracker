---
id: PTL-7
title: "QA gate & calm guard scripts"
status: Todo
priority: high
project: foundations
milestone: M1 First Bloom
labels: [infra]
assignee: qa-playtester
estimate: 3
parent: null
blocked_by: [PTL-8, PTL-11]
branch: null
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

### Approach
Two small bash scripts with no dependencies beyond what's installed. `qa.sh` is an orchestrator: it runs each step, records ✓ / ✗ / skipped, prints a summary and exits non-zero if any step failed. `check-calm.sh` is a set of `grep -rnE` rules over `App/` and `Packages/` Swift sources and string catalogs, minus the design-system package for colour rules, with an allowlist (`scripts/calm-allowlist.txt`, one `path:line  # reason` per line).

### Files / areas
- `scripts/qa.sh`
- `scripts/check-calm.sh`
- `scripts/calm-allowlist.txt`
- `scripts/env.sh` — reuse it to locate Xcode for the `xcodebuild` step

### Branch
`chore/ptl-7-qa-gate`

### QA
Walk the QA test points with scratch files on the branch (removed before merge); run both scripts on a clean tree; confirm the "skipped" path by hiding a tool from `PATH`.

### Vibe check
Chill: the guard catches harsh words and stray colours so nothing stressful slips into her app.

## Activity

- 2026-11-02 19:38 · brody · created in Todo
- 2026-11-02 19:38 · qa-playtester · plan written
- 2026-11-02 19:46 · brody · milestone: QA gate → M0 Seedling
- 2026-12-18 16:48 · claude · milestone: M0 Seedling → M1 First Bloom
- 2026-12-18 16:48 · claude · blocked_by: +PTL-8 +PTL-11
