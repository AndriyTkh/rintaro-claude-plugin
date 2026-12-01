# Setting up a project or an event

Tools: `get_workspace_guide`, `list_spaces`, `search_tasks`, `create_space`, `create_folders`, `create_task`,
`get_space_access`. The prompt `set_up_project_or_event` holds the same steps for clients without this skill.

1. Read the guide: where a new project or event goes, its standard subfolders, naming, who should see it.
2. Check what exists (`list_spaces`, `search_tasks`) so nothing is duplicated.
3. Ask for what is missing: the name, the main deadline, the people involved.
4. Propose the set-up in one view: the folder and its subfolders, who will see them (new subfolders inherit the
   folder's access), the top-level task, and the milestone, deliverable and deadline tasks under it with dates.
5. On a yes, create in that order: `create_space` (the folder), `create_folders` (its subfolders, all in one
   call), `create_task` with "space_id" (the top-level task), then `create_task` with "parent_id" for the tasks
   under it. Tasks for other people are proposals to them.
6. Show what was made with the activity ids; `undo_change` on each reverts it.
