# A grant call: adding, reading, fit, stages, drafting

Tools: `create_folders`, `upload_file`, `read_file_text`, `view_file_pages`, `create_task`, `update_task`,
`link_files`, `search_tasks`, `get_file`, `add_comment`.

`Grants/Calls/<Funder> - <Call> <year>/call.md`

```
# <Funder>: <Call>
- Link:
- Found in: (source, date)
- Stage: new
- Owner:
- Repeats: (no / yearly, usual month)

## Dates
- Closes: <date> — "<quote>" (<page or section>) — unconfirmed
- (opens, second stage, results: same form)

## Money
- Amount: ... — "<quote>" (<page>) — unconfirmed
- Co-financing:

## Who can apply
- [ ] <criterion> — pass / fail / unknown — "<quote>" (<page>)

## What to send
- [ ] <document> (owner, date)

## Rules
- AI use: (allowed / must disclose / forbidden) — "<quote>"
- Other limits: (one application per organisation, other funding to declare)

## Fit
- Eligibility: ...
- Themes: ...
- Funder's past awards: ...
- Verdict: fits / does not fit / unknown, because ...

## Decision
- (who, date, what)
```

**Adding a call**

1. `search_tasks` and the Calls folder first: the call may be there already (a new round gets a new folder).
2. The folder, the guidelines saved in it, then `call.md`. Read the guidelines from the saved file
   (`read_file_text`; `view_file_pages` for a scan), not from memory of the web page.
3. Every extracted field (deadline, amount, eligibility, documents) carries the verbatim quote and its page or
   section, and "unconfirmed". No quote, no field. Time zones and "postmarked by" wording are quoted, not
   converted silently.
4. The task: title "<Funder>: <Call>", due = the closing date, the owner the person names, `call.md` linked.
   A subtask per required document.
5. An invitation nobody asked for: check for an up-front fee, "shortlisted" without having applied, or a paid
   award. Any of these: say so first and stop there.

**Fit** has three parts, each said apart: eligibility (every criterion pass, fail or unknown, against
`profile.md`); matching themes; what is known of the funder's past awards. One failed criterion is "does not
fit", however good the themes. The person decides; you write their decision under Decision.

**Stages**, in order: new, fits, preparing, in review, submitted, won, lost, skipped. Use the workspace's own
task statuses where they match; else keep the stage in `call.md` and the first line of the task. Moving a stage
is `update_task` plus the file, on the person's word.

**Drafting**: only from `facts.md` and the documents folder; note in the draft which sections an agent wrote,
so the AI-use disclosure can be made; a call that forbids AI use gets no drafted text, only a checklist.
