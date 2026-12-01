# Rintaro Sync: state, errors, changes

Tools: `list_sync_devices`, `list_sync_pairs`, `list_folder_changes`, `list_files`, `list_imports`,
`get_import_report`, `revoke_sync_device`.

Rintaro Sync runs on a PC and keeps paired folders in step with Rintaro. You see what the server knows: each
device's last report. You cannot see the PC's disk from here, and you cannot start, pause or repair a sync.

1. "Is sync working?": `list_sync_devices` (the person's own; `everyone` for the workspace, with the right to
   see it). Per PC: state (idle, syncing, paused, problem), last seen, last sync, problem count and last error.
   No device: no PC is signed in; point to Sync devices in the app, where the installer is.
2. Folder pairs: `list_sync_pairs` gives the Rintaro folder, the local folder's own name (never its full path),
   state, file and byte counts, last sync and last error.
3. Read the state plainly:
   - idle with a recent last sync: in step as of that time;
   - last seen long ago: the PC is off, asleep or offline; nothing is wrong in Rintaro;
   - paused: the app paused itself (for example before a large delete) or the person paused it; it waits for
     them in the app on that PC;
   - problem: quote the last error, and say what the person can do on the PC (free disk space, close the open
     file, sign in again). Do not guess a cause the error does not name.
4. "Did my files arrive?": `list_files` on the Rintaro folder against the pair's file count; for an upload made
   with the upload tools or the app, `list_imports` and `get_import_report` list what was skipped or refused.
5. "What changed in this folder?": `list_folder_changes` on the folder tree, oldest first; pass the returned
   `cursor` next time and call again while `more`.
6. Two copies of one file (a conflict copy): show both with their dates and who changed them; the person chooses.
   The other is archived only on their word.
7. A lost or retired PC: `revoke_sync_device` signs it out and stops its sync; files already in Rintaro stay.
   Name the person and the device, and ask first.
