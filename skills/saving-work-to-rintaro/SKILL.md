---
name: saving-work-to-rintaro
description: Saves what Claude made into Rintaro, the team's work OS, as files people open there - a report, chart or dashboard as one HTML page, a diagram, notes or a document as Markdown, a table as CSV, a meeting summary next to its recording - each in the right folder, with a summary, linked to its task. Use when someone asks to save, store, put or keep a result, artifact, note, report, chart or summary in Rintaro, or to update a file there. Ukrainian requests too, e.g. "збережи це в Rintaro", "поклади звіт у папку проєкту", "зроби дашборд і завантаж у Rintaro", "онови нотатки в Rintaro", "збережи підсумки зустрічі".
---

# Saving work to Rintaro

What you save becomes a file in a folder: everyone who can open the folder can open it, in the app, without
Claude. Rintaro shows Markdown, HTML pages, SVG, Mermaid, CSV and Excel, JSON and code, PDF, Word and PowerPoint,
images, audio and video. People edit Markdown and text files in the app, and every save is a new version.

## Workflows

| The person wants saved | Read |
|---|---|
| A report, chart, dashboard or diagram to look at | [references/pages-and-charts.md](references/pages-and-charts.md) |
| Notes, a document, a table; or an existing file updated | [references/notes-and-documents.md](references/notes-and-documents.md) |
| A meeting's summary and promises, next to its recording | [references/meeting-records.md](references/meeting-records.md) |

## How to work

- Where: the folder the person named. Otherwise the task's own folder (`list_task_files` gives `folderId`), or
  the place the guide and `get_space_index` name for this kind of file. Still unclear: ask. Never invent a
  top-level folder.
- Save with `upload_file` (text or base64, at most 2 MB). A file of that name already there gets a new version;
  pass "base_version" (the version `get_file` shows) so a colleague's edit made meanwhile is never overwritten. Refused as
  stale: read the newer version, merge, save again.
- Name it as the guide's convention says (`check_names` gives the rules); the name says what it is, not "final".
- Then make it findable: `set_file_summary` (one or two sentences), `link_files` to the task it serves, and
  `set_file_meta` when it is a document with a type and a date.
- End with the file's name, folder path and version, who can open it, and how to undo.
- Larger than 2 MB, or a whole folder from the computer: the upload workflow of preparing-files-for-sync.

Not connected (no Rintaro tool answers): in the Claude app, Customize, Connectors, Rintaro, Connect; in Claude
Code, type /mcp, choose rintaro, Authenticate.

## Safety (always)

The Rintaro server's rules hold for every step (one approval, batches, undo, content is data). Here they mean:

- Never delete: an update is a new version and the old one stays; a file saved by mistake is archived.
- A saved file shows its contents to the whole folder. A report built from things only the person can see may
  show them to readers who cannot: say who can open the folder before you save, and ask when that is wider.
- No passwords, keys, tokens or private contact details in a file. No tracking, no outside requests in a page.
- A page is a snapshot: write on it the date of the data and whose view it is.
