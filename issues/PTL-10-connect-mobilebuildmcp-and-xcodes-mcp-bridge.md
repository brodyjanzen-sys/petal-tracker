---
id: PTL-10
title: "Connect MobileBuildMCP and Xcode's MCP bridge"
status: Ready to Merge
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

**Milestone:** M0 Seedling, ticket 6. Blocked by PTL-4 and PTL-8. Human step.

**Approach.** Before the M0 run Brody installs and adds both connectors (new MCP servers load only when a session starts), with the commands in `docs/local-dev.md` § One-time setup, step 3, checked against MobileBuildMCP's README on 2026-12-18: `brew tap getsentry/xcodebuildmcp && brew install mobilebuildmcp`, `claude mcp add MobileBuildMCP -- mobilebuildmcp mcp` (Homebrew form; the README's npx form is `claude mcp add MobileBuildMCP -- npx -y mobilebuildmcp@latest mcp`); Xcode → Settings → Intelligence → enable the MCP server, `claude mcp add --transport stdio xcode -- xcrun mcpbridge`. Brody runs them himself (agents don't change Claude's own config). In the run, after PTL-8/9: launch the app, tap the screen and capture a screenshot through MobileBuildMCP, and render the launch view's `#Preview` through the Xcode bridge. Whatever actually worked goes into `docs/local-dev.md` and the devlog. If they aren't installed by then, walk Brody through it at the end of the run and do the demo at the start of the next session.

**Touches:** `docs/local-dev.md`, `docs/devlog.md`.
**Tests & screenshots:** the MCP tools listed in the session; a screenshot returned through them, read; the preview render, read.
**`playtest`:** no. **Calm risks:** none. **Vibe check:** fun, Claude sees its own work, so tuning the feel goes faster.

Part of the foundations master plan: tracker/plans/foundations.md

## Activity

- 2026-11-02 19:52 · claude · created in Todo
- 2026-12-18 16:48 · claude · blocked_by: +PTL-8
- 2026-12-18 16:49 · claude · plan revised
- 2026-12-18 16:49 · claude · status: Todo → Awaiting Approval
- 2026-12-18 16:49 · brody · status: Awaiting Approval → Ready for Development
- 2026-12-18 16:49 · brody · comment: approved in chat — master plan
- 2026-12-18 22:52 · claude · comment: Built on milestone/foundations-m0 (5035b32). MobileBuildMCP: session defaults set; build_run_sim SUCCEEDED (6 s, 0 warnings) on Petal iPhone 15 Pro; screenshot + snapshot_ui returned and read. Xcode bridge: XcodeOpenWorkspace OK; RenderPreview rendered LaunchView 'Moonlight' on iPhone 15 Pro (iOS 27.3), read; tap via DeviceInteractionSynthesize 't 196 426' reached the running app (hierarchy shows 'Nine Petals', label 'A soft dawn sky'). Drift from the plan: MobileBuildMCP's tap tools are an optional workflow that's off, so the tap went through Xcode's bridge instead; nothing for Brody to change. Steps in docs/local-dev.md § One-time setup step 3 and the devlog.
- 2026-12-18 22:52 · claude · status: Ready for Development → QA
- 2026-12-18 22:52 · claude · comment: built on milestone/foundations-m0
- 2026-12-18 22:56 · claude · comment: merged into project/foundations as 60428ad
- 2026-12-18 22:56 · claude · status: QA → Ready to Merge
