# Project progress

Tools: `search_tasks`, `list_subtasks`, `work_summary`.

1. `search_tasks` with the project's folder ("space_id") for its top-level tasks (no `parentId`), with their due
   dates.
2. For each top-level task and the milestone and deliverable tasks under it (`list_subtasks` with "all_levels"): how many are done, what is late,
   and the next date.
3. `work_summary` for the current period to show momentum: done and slipped since the last update.
4. Write it per top-level task: on track, at risk (with why), late; then the next three dates. Change nothing.
