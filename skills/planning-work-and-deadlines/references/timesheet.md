# Logging hours

Tools: `get_timesheet`, `search_tasks`, `log_hours`, `log_hours_batch`, `set_time_note`.

1. `get_timesheet` for the week in question: what is logged already.
2. Turn the person's words ("Monday 3 hours on the filter tests") into entries: day, task (find it with
   `search_tasks`), hours, optional note. Unclear task: ask.
3. Show the entries as a table and wait for a yes. One entry: `log_hours`. A week or more: `log_hours_batch`,
   which saves all or nothing (one unknown task refuses the lot: fix it and send again).
   Notes with `set_time_note`.
4. There is nothing to submit and nobody approves hours: they count as soon as they are logged and can be changed at
   any time, in any week. If the person asks to "submit" or "approve" a week, tell them that is no longer needed.
