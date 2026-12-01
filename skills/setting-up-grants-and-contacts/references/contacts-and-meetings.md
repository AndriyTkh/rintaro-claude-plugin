# Organisations, people, meetings and promises

Tools: `find_files`, `read_file_text`, `create_folders`, `upload_file`, `get_file`, `create_task`,
`search_tasks`, `link_files`, `list_people`, `get_transcript`.

`Contacts/Organisations/<Organisation>/about.md`

```
# <Organisation>
- Kind: (funder, mentor, client, partner, media, state body)
- What it is:
- What it is to us:
- Our lead: (team member)
- People: (links to the person files)
- Calls and grants: (links)
```

`Contacts/Organisations/<Organisation>/<First Last>.md`

```
# <First Last>
- Role:
- Kind: (funder officer, mentor, client, partner, journalist)
- Our lead:
- State: (new, in touch, waiting on us, waiting on them, quiet, closed)
- How we talk: (channel)
- We promised:
- They wait for:
- Next touch: (date; the task is the reminder)

## About
(what matters for working with this person)

## Log
- <YYYY-MM-DD> <meeting or message, one line> (link to the meeting folder)
```

`Contacts/Meetings/<YYYY-MM-DD> <title>/summary.md`: headings People, About, Decided, We promised, They promised,
Open questions, Notes; promises as checkboxes with who and by when.

1. Look before you add (`find_files` by name): one file per person, one folder per organisation. A person who
   moved keeps their file; note the move in the log and under the new organisation's People.
2. Write only what the person told you or a document in the workspace says. Nothing about a person from general
   knowledge or the web unless the person asked for that and sees the source.
3. Links between the files are relative paths, in angle brackets when a name has spaces:
   `[Kickoff](<../../Meetings/<YYYY-MM-DD> Kickoff/summary.md>)`.
4. After a meeting: the summary (from the transcript with `get_transcript`, or the person's notes), a log line
   in each person's file, and the State and Next touch brought up to date.
5. Every promise and next touch is a task in Contacts: `create_task` with the owner (`list_people`) and the
   date, `link_files` to the person's file. Tasks for other team members are proposals to them.
6. A person file with no open task and no "nothing expected" note is a gap: list such files when asked "who are
   we forgetting" (`search_tasks` against the person files).
7. Phone numbers and private e-mail addresses stay out of these files unless the team decided otherwise; "How
   we talk" names the channel, not the number.
