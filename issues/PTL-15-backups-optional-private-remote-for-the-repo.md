---
id: PTL-15
title: "Backups: optional private remote for the repo and tracker"
status: QA
priority: low
project: foundations
milestone: M1 First Bloom
labels: [human, infra]
assignee: brody
estimate: 1
parent: null
blocked_by: []
branch: milestone/foundations-m1
created: 2026-11-02
updated: 2026-12-18
---

## User story

As Brody, I want an off-machine backup of the code and the tracker, so months of work (and her secrets) aren't lost if this Mac dies.

## Acceptance criteria

- [ ] Decision recorded: private GitHub repos vs. Time Machine/iCloud Drive only
- [ ] If remote: private repos for main repo and `tracker/`, pushed only on Brody's explicit word
- [ ] Personal secrets file stays out of any remote (verified)

## QA test points

- `git ls-files | grep -i secrets.local` returns nothing on every remote-tracked repo.
- Vibe: chill

## Plan

**Milestone:** M1 First Bloom, ticket 4 (no blockers). Human step.

**Approach.** Decision (planning, 2026-12-18): a second private GitHub repo for the tracker; the code already backs up to `origin` (private). Brody creates an empty private repo (e.g. `petal-tracker`) before M1. In the run: check that no secrets file is tracked in either repo (`git ls-files | grep -i secrets.local`, both repos); update `docs/local-dev.md` and add an update note to `docs/adr/0002-local-tracker.md`; devlog entry. Adding the remote and pushing are never inside a command: they happen in chat, only on Brody's word "push", every time. The ticket stays open (Ready to Merge) until the first push is done.

**Touches:** `docs/local-dev.md`, `docs/adr/0002-local-tracker.md`, `docs/devlog.md`.
**Tests:** the `git ls-files` check returns nothing on both repos; after the push, the remote shows the tracker's latest commit.
**`playtest`:** no. **Calm risks:** secret tickets live in a private repo she can't see. **Vibe check:** chill, months of work and her secrets are safe if this Mac dies.

Part of the foundations master plan: tracker/plans/foundations.md

## Activity

- 2026-11-02 19:52 · claude · created in Todo
- 2026-12-18 16:49 · claude · plan revised
- 2026-12-18 16:49 · claude · status: Todo → Awaiting Approval
- 2026-12-18 16:49 · brody · status: Awaiting Approval → Ready for Development
- 2026-12-18 16:49 · brody · comment: approved in chat — master plan
- 2026-12-18 23:12 · claude · comment: Built on milestone/foundations-m1 (c6d1a3d): local-dev.md § Backups and an ADR 0002 update note. Checked: `git ls-files | grep -i secrets.local` prints nothing in the code repo and in tracker/; Secrets.local.json is ignored by .gitignore:28. Tracker has no remote yet. Still open: Brody adds the private petal-tracker repo as the tracker's remote and says "push" (in chat, never inside a command).
- 2026-12-18 23:21 · claude · status: Ready for Development → QA
- 2026-12-18 23:21 · claude · comment: built on milestone/foundations-m1
- 2026-12-18 23:21 · claude · branch: none → milestone/foundations-m1
