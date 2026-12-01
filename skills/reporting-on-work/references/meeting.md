# A recorded meeting: what was said and decided

Tools: `list_transcriptions`, `get_transcript`, `start_transcription`, `rename_speaker`, `find_files`,
`list_file_tasks`.

1. Find the recording's transcript: `list_transcriptions` (newest first, or for one recording). A long
   meeting comes in pages: `get_transcript` again with `offset` = `nextOffset` until it ends.
2. No transcript yet: `start_transcription` queues one. It runs in the Rintaro Engine on the person's own PC, so
   it starts when their engine is running; say that, and that the transcript appears next to the recording.
3. Write the summary from the transcript only:
   - what it was about, in two lines;
   - decided: each decision, with who said it and the time in the recording;
   - promised: who will do what by when, ours and theirs apart;
   - open questions.
   Mark anything unclear in the recording as unclear; do not smooth it over.
4. "Speaker 2" is not a name. Ask the person who is who, then `rename_speaker`; never name someone from the
   sound of the talk alone.
5. Offer the next steps, each on a yes: the summary saved next to the recording (saving-work-to-rintaro), and a
   task for each promise (planning-work-and-deadlines, tasks from text).
