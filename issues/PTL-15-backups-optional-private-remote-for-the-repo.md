---
id: PTL-15
title: "Backups: optional private remote for the repo and tracker"
status: Todo
priority: low
project: foundations
milestone: M1 First Bloom
labels: [human, infra]
assignee: brody
estimate: 1
parent: null
blocked_by: []
branch: null
created: 2026-11-02
updated: 2026-11-02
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

_Plan via /ticket-plan._

## Activity

- 2026-11-02 19:52 · claude · created in Todo
