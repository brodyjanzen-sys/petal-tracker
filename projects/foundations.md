---
slug: foundations
name: Foundations
icon: "🌱"
lead: ios-engineer
status: active
initiative: bloom-1
horizon: now
target: null
milestones:
  - name: "Workflow & tracker"
    description: "Repo skeleton, ticket workflow, slash commands and the local tracker."
  - name: Research
    description: Competitive research and the feature-parity matrix that seeds the backlog.
  - name: Toolchain
    description: "Xcode, simulator runtime, XcodeGen, SwiftLint and SwiftFormat on Brody's Mac."
  - name: App shell
    description: "XcodeGen project and a SwiftUI app that boots to a calm, empty screen with the packages wired in."
  - name: QA gate
    description: "One command that says whether a change is safe to merge, including the calm-rule guard."
---

Everything that makes the rest possible: the repository layout, the ticket workflow the agents follow, the toolchain on Brody's Mac, an empty-but-real app shell, and the QA gate every change has to pass. None of it is visible to Player One, but all of it shows up later as calm, reliable progress.

Done means a fresh checkout builds and tests with one command, the tracker is the single source of truth for what is happening, and `scripts/qa.sh` is green before anything merges into `staging`.
