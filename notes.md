# Notes

## Day 1 – Setup & how the web works
1. What happens when I type a URL and press Enter? Enter the web
2. What's the difference between `file:///` and `http://127.0.0.1:5500`? File ran locally. http://127 etc run by server.
3. What did I see in the Network tab when panning the OSM map? It's url location
## Day 1 – Semantic HTML & forms
- `for` on a label must match the input's `id`.
- Submitting a form puts data in the URL as a query string: `?name=value&name2=value2`.
- Inputs without `name` are not sent.\
## Day 1 – Tables, attributes & accessibility

### Table structure
- `<table>` → `<caption>` (title), `<thead>` (header), `<tbody>` (data), `<tfoot>` (summary/total)
- `<tr>` = row, `<th>` = header cell, `<td>` = data cell
- `<th scope="col">` tells screen readers the cell is a column header

### Attributes
- `id` → unique, once per page (e.g. `<div id="map">` for Leaflet later)
- `class` → reusable group label, mainly for CSS
- `data-*` → custom data stored on an element (e.g. `data-lat`, `data-lon`)
- JS reads `data-*` via `.dataset`:
  `document.querySelector(".city").dataset` → `{lat: '-6.21', lon: '106.85'}`
- `.dataset` values are always strings, not numbers

### Accessibility
- Always add `alt` to `<img>`
- Use semantic tags and `<label for>` so screen readers understand the page

### Validator (validator.w3.org)
- Paste the WHOLE file (Ctrl+A) in "Validate by Direct Input"
- Missing doctype/title/charset errors = only part of the file was pasted
- "Validate by URI" can't reach 127.0.0.1 (local only); use the GitHub Pages URL instead

### Idea for later
- Click a table row → map zooms to that city (using `data-lat`/`data-lon`)