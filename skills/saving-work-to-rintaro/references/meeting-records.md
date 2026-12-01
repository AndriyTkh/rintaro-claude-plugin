# A meeting's record

Tools: `list_transcriptions`, `get_transcript`, `rename_speaker`, `get_file`, `create_folders`, `upload_file`,
`set_file_summary`, `link_files`, `create_task`, `list_people`.

1. The source is the transcript (`get_transcript`, every page) or the notes the person gave. No transcript yet:
   the meeting workflow of reporting-on-work starts one.
2. Where: next to the recording (`get_file` gives its folder). A workspace that keeps one folder per meeting
   names it "<YYYY-MM-DD> <title>"; make it with `create_folders` if the guide asks for that.
3. Write `summary.md` from the source only:

   ```
   # <title>, <YYYY-MM-DD>
   - People:
   - About:

   ## Decided
   -

   ## We promised
   - [ ] <what> (who, by when)

   ## They promised
   - [ ] <what> (who, by when)

   ## Open questions
   -

   ## Notes
   (short; the transcript is the full record)
   ```

4. Speakers still called "Speaker 2": ask who is who, then `rename_speaker`. Unclear passages are marked
   unclear, not guessed.
5. `upload_file`, then `set_file_summary`, and link the summary from the people's or the project's own files
   where the workspace keeps such files.
6. Promises become tasks only on a yes: ours as `create_task` for the person who promised (a proposal when it is
   not the person you work for), theirs as a follow-up task for whoever leads that contact. `link_files` ties the
   summary to each task.
