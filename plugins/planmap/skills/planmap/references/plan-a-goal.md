# Workflow: turn a goal into a plan

The user has an aim ("launch my newsletter", "learn Spanish to B1 by June") and wants a PlanMap
plan for it.

## Steps

1. **Understand the aim.** Ask only what you need, in one message: the outcome that means
   "done", any deadline, what they already have or know, and how much time they have. Skip
   questions they already answered.
2. **Check for an existing plan.** Look for a search tool (`search`) or the user's plan list
   (`universe_get`, `plan_list`). If a plan for this aim exists, offer to extend it instead of
   creating a second one.
3. **Draft the plan in the chat first.** Show:
   - a plan title (at most 80 characters) and a one-line description;
   - 5 to 12 goals in route order, each an outcome at most 80 characters long, with one line of
     detail; mark goals that can run side by side, and optional goals;
   - Link goals for key outside pages, Video goals for key videos;
   - a Linked plan for any step big enough to need its own route (create that plan the same
     way, then link it).
   Ask: "Shall I create this in PlanMap?" Change the draft until they agree.
4. **Create the plan** with a plan-creating tool (look for `plan_create`). If the user keeps
   groups, ask which group it goes in (look for `collection_list`).
5. **Add the goals in route order** with a goal-adding tool (look for `plan_add_goal`). A goal
   added without placement goes at the end and is connected from every goal that has no next
   goal, so adding them one after another builds a chain. For parallel goals, place each with
   the ids the earlier calls returned (after a goal, or with explicit predecessors and
   successors). Put the guide text (markdown) in the goal when you have useful content, and
   concrete to-dos as tasks (`goal_tasks_add`, with due dates when they matter), not as a
   checklist in the guide.
6. **Check the route.** Read the plan graph (look for `plan_graph_get`) and compare it with the
   draft. Fix a wrong connection with the connect and disconnect tools, or, for a bigger
   change, send the whole order and connection list at once (`plan_set_graph`).
7. **Report back:** the plan's title, the goals in order, and links from `public_urls_get`
   (the in-app Map and editor).

## Alternative: let PlanMap AI draft it (PAID)

If the user prefers, a plan-generation tool (look for `plan_generate_start`, then poll
`plan_generate_status`) builds a full plan with guides and images from a sentence. It uses
their AI allowance: ask first, and tell them the detail levels (Simple 5 to 8 goals,
Balanced 8 to 12, Detailed 12 to 18). For a public GitHub repository there is a similar job
(`plan_generate_from_repo`).

## Confirm with the user

- The draft, before creating anything.
- Any PAID tool, before calling it.
- Visibility: new plans start private unless the user asks otherwise. Never share the plan
  without being asked.
