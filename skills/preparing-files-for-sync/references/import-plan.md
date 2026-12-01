# Where the folders go in Rintaro

Tools: `get_workspace_guide`, `list_spaces`, `get_space_access`, `create_folders`.
The prompt `prepare_folder_for_sync` holds the report steps for clients without this skill.

1. Read the guide (structure, naming, who sees what) and `list_spaces` (the folders the person can see).
2. For each top-level local folder propose a Rintaro destination. Default when unsure: a landing folder named
   "Import - <date>" that only the person (and the Owner) can see, so nothing is shared by accident; files are
   sorted from there later (managing-rintaro-files, filing imports).
3. For each destination say who will see the files there: `get_space_access` explains it for folders the person
   manages; otherwise say that the folder's people will see them.
4. Missing destination folders: list them; create them with `create_folders` only after a yes (a new folder
   inherits the access of the folder above), and keep the activity ids for undo.
5. Three ways to get the files there; the person picks:
   - from here, with the upload tools (the upload workflow of this skill): a one-time copy;
   - the Rintaro web app (Files, Upload folder): the same, with a preview;
   - Rintaro Sync on this PC: the folder stays in step both ways from then on (Sync devices in the app has the
     installer; the person pairs the folder there).
