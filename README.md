# Petal tracker

Petal's issues, projects and roadmap, as plain files. This folder is **its own git repo**
(the main repo ignores `/tracker/`), so a ticket's status never changes when you check out a
different code branch. Every change made with `scripts/tk` is committed here automatically,
so `git log` in this folder is the full history of the project's planning.

Read it in any editor, or open the board:

```sh
scripts/tk board          # in the terminal
scripts/tk html           # writes tracker/out/index.html — open it in a browser
scripts/tk serve          # live board at http://127.0.0.1:4477 with drag-and-drop
```

## What's here

```
tracker/
  team.yml              team, members, statuses, priorities, labels, estimates, initiatives
  projects/<slug>.md    one file per project (frontmatter + description)
  issues/PTL-<n>-<slug>.md   one file per issue
  plans/<project>.md         master plans written by /project-plan (draft → approved); older
                        <project>-<m>.md files are the web app's milestone plans, kept as history
  out/                  generated board (ignored)
```

### team.yml

The vocabulary everything else must use. Statuses are **ordered** and each has a type:

| Status | Type | Aliases for `tk move` |
|---|---|---|
| Backlog | backlog | |
| Todo | unstarted | |
| Awaiting Approval | unstarted | approval, awaiting |
| Ready for Development | unstarted | ready |
| In Progress | started | progress, wip |
| QA | started | |
| In Review | started | review |
| Ready to Merge | started | merge |
| Done | completed | done |
| Canceled | canceled | cancel |

Names are case-insensitive, and any unique prefix works (`await`, `ready f`).
Priorities: urgent, high, medium, low, none. Estimates: 1, 2, 3, 5, 8.
Initiatives group projects: **bloom-1** (now), **wonder** (next), **horizons** (later).

### projects/<slug>.md

```yaml
---
slug: engine
name: Puzzle Engine
icon: "🧩"
lead: puzzle-engineer
status: active            # planned | active | paused | completed | canceled
initiative: bloom-1
horizon: now              # now | next | later
target: null              # or YYYY-MM-DD
milestones:
  - name: Core engine
    description: Grid geometry, solver, generator…
---

One to three paragraphs describing the project.
```

### issues/PTL-<n>-<slug>.md

The slug comes from the title when the issue is created and is never renamed; tools look
issues up by the `PTL-<n>` prefix. IDs are the highest existing number plus one.

```markdown
---
id: PTL-5
title: "Puzzle engine core: grid, solver, uniqueness, seeded generator"
status: In Progress
priority: urgent
project: engine
milestone: Core engine
labels: [engine, feature]
assignee: puzzle-engineer
estimate: 5
parent: null
blocked_by: []
branch: feat/ptl-5-engine-core
created: 2026-11-02
updated: 2026-11-02
---

## User story
As …, I want …, so that …

## Acceptance criteria
- [ ] …

## QA test points
- …

## Plan
The one and only plan. Revisions rewrite it in place (`tk plan`); never add a second one.

## Activity
- 2026-11-02 14:03 · brody · created in Todo
- 2026-11-02 15:10 · puzzle-engineer · plan written
- 2026-11-03 09:12 · brody · status: Awaiting Approval → Ready for Development
```

Rules worth knowing:

- Frontmatter keys always appear in the order above; `tk` rewrites them deterministically.
- The five `##` sections appear once each, in that order. Extra `##` headings (say,
  `## Vibe check`) are fine — they belong to the section above them.
- **Activity is append-only**: one line per event, `- <date> <time> · <actor> · <event>`.
  Multi-line comments continue on lines indented by two spaces.
- `blocked_by` lists issues that must be **Done** first; `tk next` hides issues until they are.
- Issues labelled `secret` are spoilers: the HTML board hides them unless "Show spoilers" is on.
  (The file itself still contains them — the toggle is a courtesy, not security.)

## Commands

Run from the main checkout or any worktree — `tk` always finds this folder
(`PETAL_TRACKER_DIR` overrides). Who did something is `--as <member>`, else `$TK_ACTOR`, else
`brody`. Writes auto-commit here; add `--no-commit` to skip.

| Command | What it does |
|---|---|
| `tk ls [--status s] [--project p] [--label l] [--assignee a] [--priority p] [--milestone m] [--all] [--json]` | Issue table. Hides Done/Canceled unless `--all` or `--status`. Filters take comma lists. |
| `tk show PTL-n [--json]` | One issue in full, plus what it blocks and its sub-issues. |
| `tk new "<title>" --project <slug> [--priority] [--labels a,b] [--assignee] [--estimate] [--milestone] [--status] [--parent PTL-n] [--blocked-by PTL-a,PTL-b] [--branch] [--body-file path\|-]` | Create an issue (status defaults to Todo). Prints the id and path. A body file must contain User story, Acceptance criteria and QA test points. |
| `tk move PTL-n "<status>"` | Change status; logs `status: A → B`. |
| `tk set PTL-n key=value …` | Change title, status, priority, assignee, labels, estimate, milestone, project, branch, blocked_by or parent. `none` clears. Lists accept `+x,-y` to add/remove. |
| `tk comment PTL-n "<text>"` | Append a comment to Activity (or pipe the text on stdin). |
| `tk plan PTL-n [--file path]` | Replace the Plan section (or pipe it on stdin); logs `plan written` / `plan revised`. |
| `tk board [--project p] [--all]` | Terminal kanban. |
| `tk projects` / `tk project <slug>` | Roadmap overview / one project with issues by milestone and progress. |
| `tk next [--assignee a]` | Ready for Development issues whose blockers are all Done, by priority. |
| `tk validate` | Check everything above; exits non-zero on errors. |
| `tk html [--out path]` | Write the self-contained board (Board · List · Roadmap). |
| `tk serve [--port 4477]` | Live board; drag a card to another column to move it (same as `tk move`, committed). |
| `tk init` | Create anything missing here (never overwrites). |

## Editing by hand

Allowed and expected — it's just markdown. Keep the frontmatter keys valid, keep one
`## Plan`, append (don't rewrite) Activity, then run `scripts/tk validate` and commit in this
folder (`git -C tracker commit -am "…"`).
