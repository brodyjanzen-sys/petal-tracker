---
id: PTL-155
title: "Host the web app & add it to her home screen"
status: Done
priority: urgent
project: web
milestone: M0 Seedling
labels: [human, infra, playtest]
assignee: brody
estimate: 2
parent: null
blocked_by: [PTL-154]
branch: null
created: 2026-11-02
updated: 2026-11-13
---

## User story

As Brody, I want the Petal web app hosted at a private-feeling HTTPS address and added to her home screen, so she can start playing.

## Acceptance criteria

- [x] Hosting chosen by Brody and set up (HTTPS, free tier); the address isn't guessable or spoilery
- [x] No personal content (love notes, dates, names) in the public web build — that stays native-only
- [x] Deployed build works from the URL on an iPhone: Share → Add to Home Screen → launches standalone, plays offline
- [x] Redeploy is one documented command (recorded in docs/local-dev.md)
- [x] Brody tries it on his own phone first, then installs it on hers (the release ritual)

## QA test points

- Open the URL in iPhone Safari; Add to Home Screen; launch; airplane mode → still plays.
- Vibe: girly · fun — it's a gift moment

## Plan

_No plan yet._

## Activity

- 2026-11-02 19:55 · claude · created in Todo
- 2026-11-02 19:55 · brody · blocked_by: +PTL-154
- 2026-11-02 19:58 · brody · comment: Brody chose Cloudflare Pages (2026-11-02). Next: he creates a personal Cloudflare account and runs 'bunx wrangler login' once; then 'bunx wrangler pages deploy web/dist --project-name <name>' on his OK.
- 2026-11-02 21:27 · claude · comment: Hosted 2026-11-02 on Brody's personal Cloudflare account (not the Spraggs work account): https://petal-bloom-1g8.pages.dev (classic Pages project 'petal-bloom', created with --force because wrangler 4.156 now delegates new Pages projects to Workers). Live check: loads, no console errors, service worker active + controlling, manifest standalone, apple-touch-icon present. Next: Brody tries it on his phone, then installs on hers. Redeploys only on his OK.
- 2026-11-02 21:27 · claude · status: Todo → In Progress
- 2026-11-02 22:22 · claude · comment: Preview channel set up (2026-11-02): Cloudflare Pages branch 'preview' → https://preview.petal-bloom-1g8.pages.dev for Brody's testing; production (her link) only changes on 'release'.
- 2026-11-02 22:55 · claude · comment: v0.2.0 is live on her link. Remaining: add it to her iPhone's home screen (Safari → Share → Add to Home Screen) — the gift moment.
- 2026-11-13 22:28 · brody · comment: Brody (2026-11-13, chat): 'all good' — Petal is on her home screen and she plays it there.
- 2026-11-13 22:28 · claude · status: In Progress → Done
