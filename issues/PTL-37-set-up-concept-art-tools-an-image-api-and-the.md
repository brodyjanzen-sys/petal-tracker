---
id: PTL-37
title: "Set up concept-art tools: an image API and the Recraft MCP"
status: Todo
priority: medium
project: design-system
milestone: M1 First Bloom
labels: [human, design]
assignee: brody
estimate: 1
parent: null
blocked_by: []
branch: null
created: 2026-11-02
updated: 2026-11-02
---

## User story

As Brody, I want the art director to be able to sketch concepts (creatures, decor, mood boards) and vector icons, so we explore visually before committing to code-drawn art.

## Acceptance criteria

- [ ] Decision + setup: one image API (Gemini preferred, ~$20) with a key stored outside the repo
- [ ] Recraft remote MCP added (`claude mcp add --transport http recraft https://mcp.recraft.ai/mcp`)
- [ ] A first mood board generated and saved under `design/references/`

## QA test points

- A Claude session can call both tools; the mood board images exist.
- Vibe: girly

## Plan

_Plan via /ticket-plan._

## Activity

- 2026-11-02 19:52 · claude · created in Todo
