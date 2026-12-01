# The structure, and setting it up

Tools: `get_workspace_guide`, `list_spaces`, `create_space`, `create_folders`, `upload_file`, `create_task`,
`link_files`, `search_tasks`, `update_space_index`, `propose_guide_change`.

```
Grants/                              top-level folder
  Company profile/
    profile.md                       who we are for a funder: the "can we apply" filter
    facts.md                         approved facts every application is written from
    documents/                       registration papers, CVs, budgets, earlier applications
  Sources.md                         where calls come from; checked how often, by whom
  Calls/
    <Funder> - <Call> <year>/        one folder per call
      call.md                        the call record
      (guidelines, forms, drafts, the submitted pack)
Contacts/                            top-level folder
  Organisations/
    <Organisation>/
      about.md                       what it is and what it is to us
      <First Last>.md                one file per person
  Meetings/
    <YYYY-MM-DD> <title>/            one folder per meeting
      summary.md
      (recording, transcript, slides, files shown)
```

Tasks, in the same folders:

- One task per call, in Grants: title "<Funder>: <Call>", due date = the deadline, assignee = the owner of the
  application, status = the stage. `call.md` linked to it. One subtask per required document, each with an owner
  and a date.
- A call that repeats yearly: when it closes, a task "Check the next round: <Call>", dated a month before the
  next expected opening.
- A won grant becomes a project of its own (planning-work-and-deadlines, a new project); reports, tranches and
  audits are tasks with dates there.
- Contacts: every promise, follow-up and next touch is a task in Contacts with an owner and a date, linked to
  the person's file.

**Setting up a workspace** (propose the whole list first; create on a yes)

1. `create_space` for the two top-level folders, with the access the person names (contacts are often narrower
   than grants); `create_folders` for the rest in one call.
2. Put the templates in as files named "_template ...md" in the folder each belongs to.
3. Fill `profile.md` and `facts.md` from the company's existing records; every fact with its source.
4. File what is already known, nearest deadlines first: calls (folder, `call.md`, task), then organisations and
   people (a task for every open promise), then past meetings that have notes or a transcript.
5. `update_space_index` on both folders (what they are for, the rule above), and offer `propose_guide_change`
   so the guide names the structure.
6. Report: what was filed, what is unconfirmed, what needs a decision.
