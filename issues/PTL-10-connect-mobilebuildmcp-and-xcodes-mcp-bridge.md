---
id: PTL-10
title: "Connect MobileBuildMCP and Xcode's MCP bridge"
status: Todo
priority: high
project: foundations
milestone: M0 Seedling
labels: [human, infra]
assignee: brody
estimate: 1
parent: null
blocked_by: [PTL-4, PTL-8]
branch: null
created: 2026-11-02
updated: 2026-12-18
---

## User story

As Brody, I want Claude to be able to build, run, tap and screenshot the app itself, so it can see its own work without me relaying screenshots.

## Acceptance criteria

- [ ] MobileBuildMCP installed (`brew tap getsentry/xcodebuildmcp && brew install mobilebuildmcp`) and added (`claude mcp add MobileBuildMCP -- mobilebuildmcp mcp`), by Brody before the M0 run (new connectors load only in a fresh session)
- [ ] Xcode → Settings → Intelligence MCP server enabled and added (`claude mcp add --transport stdio xcode -- xcrun mcpbridge`)
- [ ] Claude demonstrates: launch the app in the simulator, tap the screen, capture a screenshot
- [ ] Steps recorded in `docs/devlog.md` and `docs/local-dev.md`

## QA test points

- In a new Claude session, the MCP tools are listed and a simulator screenshot comes back through them.
- A SwiftUI preview renders through the Xcode bridge.
- Vibe: fun (faster iteration on feel)

## Plan

_Plan via /ticket-plan._

## Activity

- 2026-11-02 19:52 · claude · created in Todo
- 2026-12-18 16:48 · claude · blocked_by: +PTL-8
