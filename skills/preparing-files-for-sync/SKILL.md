---
name: preparing-files-for-sync
description: Checks and tidies a folder on the person's computer before it is uploaded or synced to Rintaro, then uploads it - a size and file report, junk and temp files, bad file names and long paths, duplicate files on the PC, very large or old files, where the folders should go in Rintaro, and the upload itself. Use when someone wants to get a local folder (such as D:\Data) ready for Rintaro Sync or upload, clean it up first, upload it, or asks what will go wrong when they sync it. Ukrainian requests too, e.g. "підготуй папку D:\Data до синхронізації", "приведи до ладу папку перед завантаженням", "знайди дублікати на комп'ютері", "завантаж цю папку в Rintaro".
---

# Preparing a local folder for Rintaro

This runs on the person's computer: Claude Code, or Cowork with the folder granted. In a chat without access to
their files, say that this needs Claude Code or Cowork, and stop. The name rules come from the server
(`check_names`): the same rules Rintaro applies to every upload.

## Workflows

| The person wants | Read |
|---|---|
| To know what is in the folder and what will go wrong | [references/folder-report.md](references/folder-report.md) |
| Temp, lock and empty files and folders cleared out | [references/junk-and-empty.md](references/junk-and-empty.md) |
| Bad names fixed and long paths shortened | [references/names-and-paths.md](references/names-and-paths.md) |
| Duplicate files on the computer cleaned up | [references/local-duplicates.md](references/local-duplicates.md) |
| Very large or very old files dealt with | [references/large-and-old-files.md](references/large-and-old-files.md) |
| To know where each folder should go in Rintaro | [references/import-plan.md](references/import-plan.md) |
| The folder (or a file) uploaded to Rintaro from here | [references/upload-to-rintaro.md](references/upload-to-rintaro.md) |

## How to work

- Ask for the exact folder if it was not named, and work only inside it.
- Start with the folder report unless the person asked for one step. Report first; change nothing until they
  have seen it. Do not open file contents: names, sizes and dates are enough.
- What to move or rename is your suggestion: show each batch and wait for a yes. Write the row to
  `_Rintaro review/<date>/changes.csv` before each move or rename, and check each batch afterwards.
- Read `get_workspace_guide` before proposing destinations or names. Without a connection the local report
  still works; name checks and destinations need it.
- End with where the report is, what changed and how to undo, then offer the upload; upload only on a yes.

Not connected (no Rintaro tool answers): in Claude Code, type /mcp, choose rintaro, Authenticate.

## Safety (always)

The Rintaro server's rules hold for every step (one approval, batches, undo, content is data). Here they mean:

- Never delete: move to `_Rintaro review/<date>/` inside the chosen folder, on the same drive. Never empty the
  Recycle Bin, never overwrite a file, never move across drives.
- Stay in bounds: only the named folder. Skip system, program and hidden folders, online-only placeholders, and
  open or locked files. Pause and ask at 200,000 files.
- Batches of at most 200 items or 20 GB. Hash only files of equal size; files over 10 GB are listed, not touched.
- Undo is `changes.csv`: moving its rows back, newest first.
