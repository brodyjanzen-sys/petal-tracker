---
id: PTL-14
title: "Choose the app's real name & bundle id"
status: Ready to Merge
priority: medium
project: foundations
milestone: M0 Seedling
labels: [human]
assignee: brody
estimate: 1
parent: null
blocked_by: []
branch: milestone/foundations-m0
created: 2026-11-02
updated: 2026-12-18
---

## User story

As Brody, I want to pick the app's real name (Petal is a codename), so the icon, home-screen label and dedication feel like hers.

## Acceptance criteria

- [ ] A shortlist of 6–10 names with short rationales, given in chat only (options inspired by her never go in the tracker or git)
- [ ] Brody picks one; bundle id `com.brodyjanzen.petal` (decided 2026-12-18 in planning)
- [ ] Display name set in the project (`InfoPlist.xcstrings`); codename Petal kept internally

## QA test points

- Home-screen label on the simulator shows the chosen name without truncation.
- Vibe: girly

## Plan

**Milestone:** M0 Seedling, ticket 3, in the same sitting as PTL-13 (no blockers).

**Approach.** I write a 6–10 name shortlist with short reasons, in chat only: options inspired by her never go in the tracker, git or the devlog. Brody picks. Bundle id `com.brodyjanzen.petal` (decided in planning; permanent once on TestFlight or iCloud). PTL-8 sets the display name via `InfoPlist.xcstrings` (`CFBundleDisplayName`); "Petal" stays the codename in code, targets and scheme. If no pick by build time, it ships as "Petal" and the pick is a one-line change at the milestone check. Only the picked name is recorded here.

**Touches:** `App/project.yml`, `App/Petal/Resources/InfoPlist.xcstrings` (both created in PTL-8).
**Tests & screenshots:** a simulator home-screen screenshot, label not truncated.
**`playtest`:** no. **Calm risks:** none. **Vibe check:** girly, her name under the icon.

Part of the foundations master plan: tracker/plans/foundations.md

## Activity

- 2026-11-02 19:52 · claude · created in Todo
- 2026-12-18 16:48 · claude · milestone: M1 First Bloom → M0 Seedling
- 2026-12-18 16:49 · claude · plan revised
- 2026-12-18 16:49 · claude · status: Todo → Awaiting Approval
- 2026-12-18 16:49 · brody · status: Awaiting Approval → Ready for Development
- 2026-12-18 16:49 · brody · comment: approved in chat — master plan
- 2026-12-18 22:41 · claude · status: Ready for Development → In Progress
- 2026-12-18 22:41 · claude · branch: none → milestone/foundations-m0
- 2026-12-18 22:42 · claude · comment: Brody picked **Nine Petals** from the shortlist (2026-12-18). Display name set in PTL-8's InfoPlist.xcstrings; codename Petal stays for targets, scheme and code.
- 2026-12-18 22:52 · claude · status: In Progress → QA
- 2026-12-18 22:52 · claude · comment: built on milestone/foundations-m0
- 2026-12-18 22:56 · claude · comment: merged into project/foundations as 60428ad
- 2026-12-18 22:56 · claude · status: QA → Ready to Merge
