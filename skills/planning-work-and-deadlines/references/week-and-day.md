# A plan for the day or the week

Tools: `needs_you`, `my_work`, `work_summary`, `workload`, `update_task`, `bulk_update_tasks`, `apply_changes`.
The prompt `weekly_plan` holds the same steps for clients without this skill.

1. "What needs me?": `needs_you`, the same list as the app's Needs you page: overdue and due work, what waits on
   their answer (plans, proposals, access requests, timesheets to review), unread mentions.
2. `my_work`: overdue, today, this week, proposals waiting.
3. Week: `work_summary` with scope "me" for the week (slipped, due, blocked), and `workload` for capacity.
4. Day brief: three to five things for today, overdue and at-risk first, then due dates; one line each with why.
5. Week plan: day by day within capacity; say what does not fit and propose what to move, with new dates.
6. Moving dates: one task with `update_task`; the same new date for several with `bulk_update_tasks`; different
   dates with one `apply_changes` (op "edit_task" per task). Your own suggestion: only after a yes.
7. Proposals: hand over to the proposals workflow of this skill.
