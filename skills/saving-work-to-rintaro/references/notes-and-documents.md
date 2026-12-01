# Notes, documents and tables; updating a file

Tools: `upload_file`, `get_file`, `read_file_text`, `find_files`, `set_file_summary`, `set_file_meta`,
`link_files`, `check_names`.

**Markdown is the default** for anything people will read and edit: notes, minutes, briefs, plans, records. The
app shows headings (with an outline), nested lists, checkboxes people can tick, tables, quotes, code with
colours, links and images, and people edit the file there with a toolbar.

- One topic per file; a first-level heading as the title; short sections. A date in the text is written out in
  full, never "today".
- Link to other files in Rintaro by relative path, and they open in the app: the target of the link is, say, `../Budget/budget.csv`.
  A path with spaces goes in angle brackets: `[summary](<../Meetings/Kickoff call/summary.md>)`. Images the same
  way, with the image file saved in Rintaro too.
- Facts carry their source: the file and page, or the task code. What you inferred is marked as such.
- Tables of data for sorting and filtering are CSV (the app shows them as a sheet); a few rows fit in a Markdown
  table. Word, Excel and PowerPoint files are shown but are edited in their own apps.

**Updating a file that exists**

1. Find it (`find_files`) and read the current text (`read_file_text`); `get_file` gives its `version`.
2. Change only what the person asked; keep their wording, order and line breaks elsewhere.
3. `upload_file` with the same name and folder, and "base_version" = the version you read. Refused as stale:
   someone saved meanwhile. Read the new version, put your change into it, save again; never save over it blind.
4. Say what changed, in a line or two, and the new version number. The earlier versions stay under Versions.

**After saving**: `set_file_summary`; `link_files` when it serves a task (its `unseen` count is people who see
the task but cannot open the file: tell the person); `set_file_meta` for a document type and the date it speaks
for.
