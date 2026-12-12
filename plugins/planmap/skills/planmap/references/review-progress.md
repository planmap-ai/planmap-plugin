# Workflow: review progress

The user asks "how am I doing?", "what's next?", or wants a status of one plan or all of them.
This workflow only reads; it changes nothing.

## Steps

1. **Get the overview.** Look for the home overview tool (`universe_get`): every personal plan
   the user owns or saved, with their own progress (counts, state, "you are here"), their
   groups and the links between plans. With an organization key that tool is refused: list the
   organization's plans instead (`plan_list`) and say that progress is per person and cannot be
   read with an organization key.
2. **Pick the plans that matter.** If the user named a plan, find it by title (ask if two
   match). Otherwise focus on plans that are underway, most recently active first.
3. **Read each chosen plan's progress.** Look for `progress_get`: every goal's state in route
   order (locked, available, in progress, done), "you are here", why a goal cannot be completed
   yet, and linked plans. Read `plan_get` too if you need goal descriptions or complete-by dates.
4. **Look across plans.** Look for `my_work_get`: goals in progress with their complete-by date
   and goals that unlocked in the last 7 days.
5. **Summarise in a few lines per plan:**
   - done out of total (and the percentage);
   - where they are ("you are here") and the next one to three available goals;
   - goals past their complete-by date, and goals in progress for a long time;
   - what is blocked, and by which required goal;
   - linked plans: a Linked plan goal finishes when its own plan does.
6. **Offer next steps** without doing them: log finished work (`references/log-progress.md`),
   plan the week (`references/plan-a-week.md`), or adjust the plan.

## Notes

- Progress is the user's own. A shared plan can be at a different point for every member.
- Goals in a plan with progress tracking off are reference material: there is nothing to
  complete, so describe it rather than reporting a percentage.
- Task checklists: `goal_tasks_list` shows which of a goal's tasks the user has ticked;
  mention open tasks on the goal they're at. Ticked tasks never make a goal done.
- Links: use `public_urls_get` for a plan's Map or Board link; never build URLs by hand.
