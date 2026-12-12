# PlanMap concepts

The words PlanMap uses, what they mean, and what an agent can and cannot do with each over MCP.

## Plans

A **plan** is one project, learning path or routine: a title, a short description, an optional
cover image, and its goals. A plan belongs to one person (a **personal plan**) or to an
**organization** (an organization plan).

- **Progress tracking** is a plan setting (on by default). With it off, the plan is reference
  material: nothing locks and nothing can be completed. It is changed in the app.
  Some goal tools still accept a per-goal `isCompletable` flag; the server decides completion
  per plan, so do not rely on that flag to make one goal reference material. Make such a goal
  optional instead, or attach the material as a resource.
- **Dates:** goals can carry a complete-by date (`completeBy`, `YYYY-MM-DD`). Dated goals show
  on the Calendar and in the user's daily work.

## Goals

A **goal** is one step or one piece of material in a plan. Every goal has a title (at most 80
characters), an optional description, and an optional **guide**: markdown the person reads
while working on it. Goal types, by the value the tools use:

| Type | Shown as | What it is |
|---|---|---|
| `CONTENT` | Content | A step or topic with its guide. The usual goal. |
| `VIDEO` | Video | A video (`videoUrl`). It completes once enough of it is watched (default 80 %). |
| `URL` | Link | A page outside PlanMap (`externalUrl`, absolute public http(s)). |
| `PLAN` | Linked plan | A whole plan of its own (`linkedPlanId`). See Linked plans. |

Goals can also carry a real-world **place** (name, address, coordinates), **resources** (links
and files attached to the plan or to a goal), and **variables** (typed values, for example the
id of a matching record in another system).

### Required and optional

A goal is **required** or **optional** (`isRequired`). A required goal that is not done locks
the goals that come directly after it on the route; an optional goal never blocks anything and
is marked Optional (with a dashed outline). New goals are required unless you send `isRequired: false`. Make a goal
optional only when skipping it is really fine.

### Tasks

A goal can hold an ordered **checklist of tasks** (a title, an optional due date and
instructions). Each person ticks tasks for themselves and can add a short completion note.
Tasks **never change plan progress**: a goal is done only when the goal itself is marked done.
A step of the route is still a goal of its own, never a task.

Over MCP (look for these names in the tool list):
- Read: `goal_tasks_list` (a goal's tasks in order, with your own ticks and notes). `plan_get`
  also returns each goal's tasks, without ticks.
- Write (editors): `goal_task_add`, `goal_tasks_add` (up to 50 at once; it stops at the first
  error and names what was added), `goal_task_update` (`clear` removes `dueDate` or
  `instructions`), `goal_tasks_reorder`, `goal_task_delete` (permanent: only restoring an
  older plan version brings it back, so confirm first). `plan_create` goals accept `tasks`.
- Your own progress: `goal_task_done_set` (tick or untick) and `goal_task_note_set`. Personal
  keys only.
- `dueDate` is a calendar date (`YYYY-MM-DD`).

## The route

**Connections** join goals: "A then B" means B comes after A. Together they form the plan's
**route**, which never loops. Goals with no connection between them can be done side by side.
A goal is **locked** while a goal directly before it on the route is required and not done
(and the person has not started it). The plan's goal order breaks ties between parallel goals and orders a plan with
no connections at all.

**"You are here"** is the goal a person is at on the route: their next goal to work on.
`progress_get` and `universe_get` return it.

Editing the route:
- Adding a goal at the end of a plan connects every goal that has no next goal to it, so adding
  goals one after another builds a simple chain. Options place it after a goal, on an existing
  connection, or between given goals.
- Deleting a goal reconnects its predecessors to its successors by default, so the route stays
  continuous.
- To reorganise a whole route, read the graph (`plan_graph_get`), then send the complete new
  order and connection list in one call (`plan_set_graph`, with the revision you read).

## Progress (per person)

**Progress is personal.** Each person's done, started and watched state is their own, and
other people never see it (members of a shared personal plan can see its shared progress,
depending on their role). One plan can be at 80 % for one person and 0 % for another.

Goal states for a person: **locked**, **available**, **in progress** (started; at most 3 per
plan at once) and **done**. A plan's state: not started, underway, in progress, complete.

- Read: `progress_get` (one plan, in route order, with "you are here" and why a goal can't be
  completed yet), `universe_get` (all of the user's personal plans), `my_work_get` (goals in
  progress and goals that unlocked in the last 7 days, across plans).
- Change: `progress_update` (complete or reopen goals, start or pause them), all-or-nothing.
- Progress tools are for personal keys only; organization keys are refused.

## Linked plans

A **Linked plan** goal (type `PLAN`) stands for a whole plan of its own, for example
"Learn SQL" inside "Become a data analyst". The goal completes **with its linked plan**: when
the person finishes the linked plan, the goal is done for them (you cannot tick it directly;
the error is `derived_completion`). If the linked plan is deleted or private, the goal is
completed by hand like any other. Use one when a step is big enough to need its own route.

- A goal can be turned into its own plan (`goal_to_plan`, undo with `goal_to_plan_undo`);
  `goal_to_plan_draft` drafts the new plan's goals with AI (PAID).
- `plan_linked_from` lists the goals in other plans that link to a plan.

## Groups

Plans can be kept in **groups** (the tools call them **collections**). Personal groups can be
nested; organizations have their own groups. Every workspace has a default "All plans"
collection. Deleting a group never deletes its plans.

## Views

The same plan opens in several **views**: **Map** (the route as a solar system), **Board**,
**Calendar** (dated goals), and more under All views: **Book**, **Wiki**,
**Places**, **Quest**, **Present**, **Poster** and **TV**. A plan's default view can be set; the
public page uses the view chosen for visitors.

## Sharing and roles

For a **personal plan**:
- **Visibility:** **Private** (only the owner), **LinkOnly** (anyone with the link can view
  without signing in; never listed) or **Public** (listed on the owner's profile and can be
  copied). A link can have a password.
- **Members** join through a single-use **invite link** (valid 14 days) with a role: **View**
  (reads the plan and its shared progress; commenting optional), **Progress** (also completes
  goals on the shared progress, can comment) or **Admin** (also edits the plan and manages its
  people and access).
- Only change sharing or create invites when the user explicitly asks.

**Organization plans** have the visibility `Organization` and keep their organization's
sharing; the personal sharing tools refuse them. Members, roles and guests of an organization
are managed in the PlanMap app.

## Organizations and keys

An **organization** is a shared workspace with members whose role is **Admin**, **Creator** or
**Member**, plus guests invited to single plans.

There are two kinds of API key:

| | Personal key | Organization key |
|---|---|---|
| Starts with | `pm_` | `pmo_` |
| Header | `X-API-Key` | `X-Organization-API-Key` |
| Created in | Settings, Agents & API (any user) | the organization's admin settings, Organization API keys (Admin or Creator) |
| Acts as | the user | the organization (changes are recorded as made by the key's creator) |
| Lists | the user's own personal plans (`plan_list`, up to 100), plus saved ones (`universe_get`) | the organization's plans (`plan_list`) |
| Can change | everything the user can | the organization's plans: plan settings, goals, the route and goal order |
| Cannot | list organization plans | create or delete plans, groups, progress, comments, files, notes, sharing, members, Trash, archive, search, activity |

A personal key of an organization Admin or Creator can still read and edit an organization plan
by its id; such plans just never appear in the personal lists. Organization plans are created
in the PlanMap app (over MCP, only a plan generated from a GitHub repository can be put in an
organization).
`organization_list` (personal key) shows the organizations the user belongs to.

## Trash, archive and versions

- **Trash:** deleting a plan or a goal moves it to Trash for **30 days**; restoring brings it
  back with the same ids and everyone's progress. Over MCP, `trash_list` and `trash_restore`
  cover the user's personal Trash; an organization's Trash is restored in the app. There is no
  permanent delete of plans or goals over MCP. Organization keys cannot delete organization
  plans.
- **Archive:** archiving a personal plan takes it off Home and out of search; nothing is
  deleted (`plan_archive`, `plan_unarchive`, `archive_list`).
- **Versions:** every plan keeps saved versions (`revisions_list`); restoring one
  (`revision_restore`) creates a new version, so it can be undone too.
- Goal **files** and personal **resources** are deleted **permanently**: confirm first.

## AI helpers (PAID)

Tools whose description starts with **PAID** use the user's AI allowance (generate a whole plan,
a goal, a guide, a cover, a draft for a linked plan, suggestions). Ask before using one, and
prefer writing goals yourself when you can. A plan generation is a job: start it, then poll its
status.
