---
id: PTL-126
title: "Secrets framework: triggers, ledger, keepsake box & personal-file loader"
status: Backlog
priority: high
project: secrets
milestone: M2 The Gift
labels: [secret, infra]
assignee: ios-engineer
estimate: 3
parent: null
blocked_by: [PTL-55, PTL-82, PTL-209]
branch: null
created: 2026-11-02
updated: 2026-12-18
---

## User story

As Brody, I want a safe way to hide surprises that trigger at the right moment, once, without ever leaking early.

## Acceptance criteria

- [ ] Trigger types: milestone, date, luck, gesture, place
- [ ] One-time ledger + hidden keepsake box to revisit
- [ ] Loads `App/Personal/Secrets.local.json`; graceful when absent
- [ ] Spoiler guard: secret content never in widgets, notifications or logs

## QA test points

- Tests for each trigger type with a faked clock; absent-file test.
- Parity: PM-10
- Vibe: fun

## Plan

_Plan via /ticket-plan._

## Activity

- 2026-11-02 19:52 · claude · created in Backlog
- 2026-12-18 23:28 · claude · blocked_by: +PTL-209
