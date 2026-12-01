# Restructuring the task tree

Tools: `search_tasks`, `get_task`, `list_subtasks`, `move_task`, `related`, `apply_changes`, `plan_changes`,
`apply_plan`.

1. Find the tasks in question with `search_tasks` (and `list_subtasks` for a task's children).
2. Propose the target: under another task (`parentId`), or the top level of a folder (`move_task` with
   "space_id"). A task's subtasks move with it; its code stays.
3. Several tasks: one `apply_changes` with an op "edit_task" change per task (or `plan_changes` first when the
   person wants to see it). Status, priority, start and due dates can be set in the same batch. Assigning people is not part of a plan: use `assign_task` separately and name the
   person.
4. The result shows when a task in a "space" visibility moves under a task in another folder, and who gains or
   loses sight of it. Show that.
5. Report what moved; refused items (no rights, a loop under its own subtask) are listed with why.
