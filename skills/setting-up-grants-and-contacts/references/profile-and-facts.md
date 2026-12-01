# The company profile and the approved facts

Tools: `find_files`, `read_file_text`, `grep_files`, `upload_file`, `get_file`, `set_file_summary`.

The profile is the filter: it answers "can we apply at all" before anyone reads a call in full. The facts file is
the only source application text is written from, so the same number is never told two ways.

`Grants/Company profile/profile.md`

```
# Profile for funders
- Legal form:
- Registered in:
- Founded:
- Team size:
- Turnover last year:
- What we do, in two sentences:
- Topics we fit:
- Who we can apply as: (company, sole proprietor, through a partner organisation: which)
- We do not apply to: (exclusions)
- Amounts worth our time: (from, to)
- Languages we can write in:
- Last reviewed: (date, who)
```

`Grants/Company profile/facts.md`

```
# Approved facts
Each fact: the text, its source, who approved it, when it must be reviewed.

## <Topic, for example Team>
- <Fact> (source: <file or link>; approved: <who, date>; review by: <date>)

## Suggested, not approved
- <Fact> (source: ...; suggested by: ...)
```

1. Fill both from the company's own documents (`find_files`, `grep_files`, `read_file_text` in the documents
   folder and elsewhere in the workspace). Every line names its source file and page.
2. What no document says stays empty with a question for the person; do not fill a gap from general knowledge.
3. Everything you add to `facts.md` goes under "Suggested, not approved". Only a person moves a fact up, in the
   app or by telling you who approved it and when.
4. A fact past its "review by" date is raised, not silently reused.
5. Save with `upload_file`; an update passes "base_version" (the version `get_file` shows).
