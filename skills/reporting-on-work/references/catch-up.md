# Catching up since a date

Tools: `changes_since`, `needs_you`, `my_notifications`, `list_activity`, `mark_notifications_read`.

1. "Catch me up" with no date: `changes_since`. It continues from where the person last caught up (the last
   seven days the first time) and saves the new place; call again while `more`. A date they named ("since
   Friday"): pass it as `cursor`.
2. It answers with activity on what the person can see (who, through which agent, undoable or not), new files,
   mentions of them and the requests they left for you. `list_activity` narrows to one folder, task or person.
3. `needs_you` for what waits on them now: overdue and due work, proposals, access requests, unread mentions.
4. Write what matters to the person first: new or changed tasks of theirs, mentions, proposals waiting, deadlines
   that moved. Then the rest in a few lines. Changes made by an agent for someone are said as such.
5. Change nothing, except: if the person asks, mark the notifications you showed as read with
   `mark_notifications_read` (their ids from `my_notifications`).
