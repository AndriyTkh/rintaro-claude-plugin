# Hours

Tools: `get_timesheet`, `hours_report`, `list_people`, `search_tasks`.

1. `get_timesheet` gives a person's week; reading other people's sheets needs the hours-review permission, so the
   person may only see their own. Say so when others are missing.
2. Collect the weeks in the period, then sum by person, top-level task (`hours_report` groups by it) and month.
3. Show a table with totals. Every logged hour counts (nobody approves weeks); the running week may still grow.
4. Change nothing; corrections go through the timesheet workflow of the planning skill.
