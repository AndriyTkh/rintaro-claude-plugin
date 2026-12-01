# Finding a file, or reading what it says

Tools: `search`, `find_files`, `grep_files`, `read_file_text`, `list_folder_contents`, `get_file`,
`list_file_tasks`, `list_archive`, `get_file_link`, `extraction_status`.

1. By name: `search` limited to files ranks names across every folder the person can read. It takes the web
   search syntax: several words, prefix*, ~typo, type:pdf, updated:last-30d, owner:me.
2. By place or pattern: `find_files` with a glob, as with Glob: a folder path, `**` for any depth, `*` within a
   name, {a,b} for alternatives (for example **/*.{step,stl}). `list_folder_contents` lists one folder.
3. By what it says: `grep_files` searches the text inside files and answers with the file, the anchor (page,
   sheet, slide) and the line. Its `unsearched` count is files without text yet (scans, not extracted): say so
   instead of "nothing found"; `extraction_status` says why.
4. To answer from a document: `read_file_text`, page by page (`start` = `next`). Quote the passage and name the
   file and the page, sheet or slide it stands on. Canonical and current files win over superseded ones.
5. Show at most five matches, best first: name, folder path, last change and who made it (`get_file` gives the
   versions; `list_file_tasks` the tasks that link it).
6. Nothing found: "not found, or not shared with you". Offer the archive (`list_archive`) and the folder's
   responsible person.
7. The person wants to open it: `get_file_link`, a download link that works for a few minutes, for them only.
