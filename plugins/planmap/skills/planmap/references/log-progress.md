# Workflow: update progress after work

The user finished something ("I shipped the signup page", "done with chapter 3") or you just
finished work with them, and it should show in PlanMap.

## Steps

1. **Collect what was done**, in their words or from the work you just did together.
2. **Find the matching goals.** Look for `search` (goals by title, with the user's own status)
   or read the plan with `progress_get`. Match by meaning, not only by exact words.
3. **Confirm the mapping** in one message: "I'll mark these done in <plan>: <goal titles>.
   OK?" Include goals you are unsure about as questions. Never mark a goal you did not confirm.
4. **Update progress** with the progress tool (look for `progress_update`): one call per plan
   with all its changes. Each op is `{kind: "goal", targetId: <goal id>, value: true}` to mark a
   goal done (`false` reopens it). The call is all or nothing: if one op fails, nothing is
   written. Sending the same ops again changes nothing.
5. **Handle refusals** by their code, then retry only the corrected batch:
   - `goal_locked`: a required goal before it is not done. Ask whether that one is done too.
   - `derived_completion`: it is a Linked plan goal; it completes when its linked plan does.
     Update the linked plan's goals instead.
   - `not_watched`: a Video goal needs enough of the video watched first (it says how much).
   - `not_completable`: the plan has progress tracking off; nothing to complete.
   - `wip_full`: only for start ops; at most 3 goals in progress per plan.
   - `unknown_target`: the id is not in this plan. Re-read the plan; never guess an id.
   - `password_required`: the plan has a link password (the plan's own password, never the API
     key). Ask the user for it and pass it in the tool's `password` field, or let them open the
     plan in the app.
6. **Report back** from the result: what is now done, which goals just unlocked, and whether
   the plan is complete. Suggest the next available goal.

## Optional extras (ask first)

- **A private note** on a goal (look for `goal_note_get` then `goal_note_set`): the note is
  replaced as a whole, so read it, append, and send the full text.
- **A comment** on a goal (look for `goal_comment_add`): everyone who can read the plan sees
  it, and the plan's author (and the author of a comment you reply to) is notified, so confirm
  the text.
- **Tasks:** tick finished checklist tasks with `goal_task_done_set` (and a short note with
  `goal_task_note_set` if the user gave one). Tasks never change progress: the goal is done
  only when you complete the goal itself.

## Notes

- Progress changes are the user's own and private. Do not edit the goal's plan-wide `status`
  field to record progress.
- The first progress write on a plan the user does not own saves it to their plans.
- Organization keys are refused for progress: a person's progress needs their personal key.
