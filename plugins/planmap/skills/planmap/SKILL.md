---
name: planmap
description: Work with the user's PlanMap plans through the PlanMap MCP server. Use when the user mentions PlanMap, a plan, roadmap or learning path they keep there, its goals or their progress, or asks to turn an aim into a step-by-step plan, review how far along they are, plan their week, log work they finished, or set up a shared plan for a team. Covers PlanMap's concepts (plans, goals and their types, the route, required and optional goals, linked plans, per-person progress, groups, views, sharing, organizations, Trash and versions), safe habits for reading and changing plans, error handling, and five step-by-step workflows.
---

# PlanMap

PlanMap is a visual planner. A **plan** is a set of **goals** joined by **connections** into a
**route**: what comes first, what unlocks next. Each person who follows a plan has their own
**progress** on it. People open plans as a Map, a Board, a Calendar and other views, keep them
in groups, share them, and work on them in personal or organization workspaces.

You reach PlanMap through its MCP server (usually installed under the name `planmap`). The
server acts as the user whose API key it was given. Read `references/concepts.md` before your
first change to a plan.

## Start every session the same way

1. **List the server's tools.** Work only with tools the server actually lists; names below are
   examples to look for, not a promise. If the server is missing, fails to connect, or lists no
   tools, the API key is missing or wrong (see Errors). Do not guess tool names.
2. **Read before you write.** Get the user's plans first. For a personal key, look for
   `universe_get` (every personal plan they own or saved, with their own progress and groups);
   `plan_list` lists the plans they created (with an organization key: the organization's
   plans). Use `search` to find a plan or goal by words.
3. **Read the plan before you edit it.** Look for `plan_graph_get` (every goal in order, every
   connection, the plan's revision) and `plan_get` (full goals with guides). Edit from what you
   just read, not from memory.

## How to work well

- **Never invent ids.** Use plan, goal, group and user ids only from tool results. If two plans
  or goals match what the user said, ask which one.
- **Titles are short.** At most 80 characters (the server rejects longer goal titles). Put
  detail in the description or the goal's guide (markdown).
- **Write goals as outcomes**, something you can tell is done: "Signup page live", "Read
  chapters 1 to 3", not "Work on signup" or "Reading".
- **Keep the route meaningful.** Connect goals in the order they must happen. Goals that can
  run side by side share a predecessor. The route can never loop.
- **Your progress is not the plan.** Marking a goal done for the user is a progress change
  (look for `progress_update`); it is private to them. A goal's `status` field in the editing
  tools is the plan-wide authoring status every learner sees: do not use it to log the user's
  progress.
- **Confirm before anything destructive or visible to others**, in plain words, with the titles
  involved: deleting plans or goals, moving goals to another plan, replacing a whole route,
  restoring an older version, changing who can see a plan (including the `visibility` and
  `password` fields of the plan tools), creating invite links, changing or removing members,
  posting comments, and anything described as **PERMANENT** (goal files,
  personal resources). Tools marked **PAID** use the user's AI allowance: say so and ask first.
- **Do not retry a failed change unchanged.** Read the current state again, fix the cause, then
  try once more.
- **Report back briefly:** what you changed, with titles, and what comes next. For links, use a
  tool that returns them (look for `public_urls_get`: the plan's in-app Map, Board and editor,
  a goal page, and the public page). Never build PlanMap URLs by hand. A public page (`/p/...`)
  only opens for others when the plan is shared by link or public.
- **Checklists go in tasks, not in the guide.** A goal can hold an ordered checklist of tasks
  (look for `goal_tasks_add`, `goal_tasks_list`, `goal_task_update`). Put concrete to-dos there,
  not as `- [ ]` lines in the guide, and never turn tasks into goals unless the user asks.
  Ticking a task (`goal_task_done_set`) is the user's own progress and never completes the goal.
- **Say who does each task when a goal mixes your work and the user's.** Pass `assignee: "agent"`
  for tasks you will do and `"me"` for the user's (`"agent"` needs `X-Agent-Name` in your MCP
  config; check with `agent_name_get`). Leave tasks unassigned when the user does them all.
  `tasks_assigned_list {assignee: "agent"}` finds your open tasks across plans.

## Security

- The API key lives in the environment variable `PLANMAP_API_KEY`, set by the user. It acts as
  them: what they can do with their plans, it can do.
- **Never ask the user to paste the key into the chat**, and never print, echo, log, or write it
  into a file you show. If it is missing, send them to the setup guide:
  https://planmap.com/agents/setup.md
- A key is revoked in PlanMap: Settings, Agents & API.

## Errors

- **The server fails to connect** (HTTP 401 Unauthorized; some hosts say "auth required",
  offer to sign in, or report an OAuth or client registration error), or it lists no tools:
  the key is missing, mistyped or revoked. PlanMap has no sign-in flow for agents; the key is
  the only way in. Ask the user to check `PLANMAP_API_KEY` and restart the agent. Do not ask
  for the key.
- **Tool errors come back as text** in a result marked as an error, for example
  `An error occurred invoking 'plan_get': Invalid plan ID`. Common shapes:
  - `Forbidden` or `Forbidden: <code>: <message>`: the user may not do this (for example a
    viewer trying to edit). `Unauthorized` on one tool while others work usually means an
    organization key on a tool that needs a personal key.
  - `<code>: <message>`, for example `goal_locked`, `wip_full`, `password_required`: read the
    code and act on it (see `references/log-progress.md`).
  - `field: message; ...`: a validation error. Fix that field and try again.
  - `rate_limited: too many <tool> calls ("<policy>" limit); retry after <n>s.`: wait that long.
    AI tools allow about 10 calls a minute.
- A change guarded by a revision or version (for example `plan_set_graph` with
  `expectedRevision`) fails when someone changed the plan meanwhile. Read again and redo it.

## Workflows

Follow the matching reference step by step:

| The user wants to | Read |
|---|---|
| Turn an aim or idea into a plan | `references/plan-a-goal.md` |
| See how far along they are and what is next | `references/review-progress.md` |
| Plan the coming week from their plans | `references/plan-a-week.md` |
| Record work they finished | `references/log-progress.md` |
| Run a shared project with a team | `references/team-project.md` |

Concepts and vocabulary: `references/concepts.md`.
