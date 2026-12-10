# Workflow: plan a week

The user wants to decide what to work on this week (or another period) across their plans.

## Steps

1. **Ask for the frame** in one message: the period (default: the next 7 days), roughly how much
   time they have, and any plan or deadline that must come first.
2. **Read what is open.** Look for `my_work_get` (goals in progress with complete-by dates, and
   goals that unlocked recently, across the plans they own or saved) and `universe_get` (every
   plan's state and "you are here").
3. **Read the candidate plans.** For each plan that is underway, look for `progress_get` to see
   which goals are available now and which are locked. Only available or in-progress goals can
   be worked on; locked goals wait for a required goal before them.
4. **Propose the week** in the chat:
   - goals already in progress first, then the next available goals on each route;
   - anything due in the period, and anything overdue;
   - at most 3 goals in progress at once in each plan (PlanMap's limit); the rest are "next";
   - fit it to the time they gave you; say what you left out and why.
5. **Ask what to apply.** Offer, and do only what they accept:
   - **Start** the chosen goals for them (a progress change, private to them: look for
     `progress_update` with start ops). If 3 goals of that plan are already in progress, the
     server answers `wip_full`; ask which one to pause.
   - **Set complete-by dates** on goals (look for `plan_update_goal` with `completeBy`,
     `YYYY-MM-DD`). This edits the plan itself, so everyone on a shared plan sees the date, and
     it needs edit rights: say so before doing it on a shared plan.
6. **Report back:** the week as a short list per day or per plan, with what you started and
   which dates you set.

## Notes

- Do not mark anything done in this workflow; that is `references/log-progress.md`.
- Organization keys cannot read or change progress. With one, plan from the plan content only and
  say that each person tracks their own progress.
- If the user wants a checklist for a goal, tell them tasks are added in the PlanMap app; the MCP
  server cannot add them.
