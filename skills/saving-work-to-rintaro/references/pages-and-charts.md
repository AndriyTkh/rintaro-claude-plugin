# A page, chart, dashboard or diagram

Tools: `upload_file`, `get_file`, `list_task_files`, `set_file_summary`, `link_files`, `check_names`.

Pick the smallest format that does the job:

| For | Save as |
|---|---|
| A flow, a sequence, a timeline, an org chart | Mermaid, a `.mmd` file with the diagram text only |
| A drawing or a static chart | SVG, one `.svg` file |
| A report with charts, a dashboard, anything interactive | one self-contained `.html` file |

Rintaro shows HTML and Mermaid inside a sandbox with no internet and no access to the app. So a page must be
complete in one file:

1. Data inside the page, as a JSON block or a script constant. A page cannot fetch anything, so read the numbers
   with the Rintaro tools first and write them in.
2. Styles inline or in a style block. Images and fonts as data: URLs; prefer system fonts.
3. Libraries only by a script tag from cdnjs, jsDelivr or unpkg: Rintaro serves its own copies of Chart.js, D3,
   ECharts, Plotly, Vega with Vega-Lite and Vega-Embed, Mermaid, Leaflet, Tailwind, Lucide, React with ReactDOM
   and Babel standalone, Recharts, three.js, Lodash, Papa Parse, math.js, Day.js and Marked. Any other library
   will not load: inline it or do without.
4. React goes into the HTML page (a script of type text/babel); a bare `.jsx` or `.tsx` file is shown as code.
5. Nothing that leaves the page works: no links out, no forms, no storage that must persist, no map tiles from
   the internet (Leaflet needs its shapes in the page).
6. Make it readable: a title, the date of the data, whose view it is ("as seen by" the person), units on axes,
   light and dark colours that both read, and a layout that works in a narrow panel and full screen.
7. Keep it under 2 MB. Large data: aggregate first, or save the table as a CSV beside the page and chart a
   summary.

Then `upload_file` with the name and the page as its text. To refresh a page later, upload the same name again: it
becomes the next version, and people who open the file see the newest one.
