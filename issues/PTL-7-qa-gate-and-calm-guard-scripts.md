---
id: PTL-7
title: "QA gate & calm guard scripts"
status: Todo
priority: high
project: foundations
milestone: QA gate
labels: [infra]
assignee: qa-playtester
estimate: 3
parent: null
blocked_by: []
branch: null
created: 2026-11-02
updated: 2026-11-02
---

## User story

As Brody, I want one command that tells me whether a change is safe to merge — and that guards Petal's calm, minimal-text rules automatically — so that quality and tone never depend on someone remembering a checklist.

## Acceptance criteria

- [ ] `scripts/qa.sh` runs, in order: `scripts/swift-test.sh`, `scripts/tk validate`, SwiftLint and SwiftFormat (lint mode) when installed, and `xcodebuild test` once the app project exists
- [ ] Missing optional tools show as "skipped", never as failures; any real failure makes the script exit non-zero
- [ ] `scripts/check-calm.sh` fails on hard-coded user-facing strings in app code outside the String Catalog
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

_No plan yet._

## Activity

- 2026-11-02 19:38 · brody · created in Todo
