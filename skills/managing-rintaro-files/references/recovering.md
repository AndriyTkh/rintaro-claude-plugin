# Getting something back

Tools: `list_archive`, `list_files`, `restore_file`, `restore_item`, `get_file`, `list_activity`, `undo_change`.

"Deleted" in Rintaro means archived: it stays restorable until the Owner purges the archive.

1. Folders and tasks: `list_archive` (filter by `kind` or the folder it sat in). Files: `list_files` with
   `archived` on the folder they were in.
2. Several matches: show name, where it was, when and by whom it was archived; ask which.
3. Restore:
   - a file: `restore_file` (refused when a file of that name is there now: say so and ask which to keep);
   - a folder or task: `restore_item`; if its old folder is archived too, ask where to put it (`spaceId`);
   - a whole batch or plan: `undo_change` with its activity id (`list_activity` finds it).
   Restoring changes nothing else, so one yes is enough.
4. An older version of a file that still exists is not lost: `get_file` lists the versions, and the person opens
   any of them in the app (Versions).
5. Not in the archive: it may have been purged by the Owner, or never shared with the person. Say both plainly
   and suggest asking the Owner.
6. End with where it is now.
