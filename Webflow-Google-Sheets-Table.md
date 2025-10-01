# Spreadsheet Widget (Google Sheets → Table)

> **Status:** Production notes for `google-spreadsheet.umd.js`
> **Use case:** Render a sortable, searchable, paginated table from a public Google Sheet in Webflow (or any site)

---

## Overview

This widget turns a block of HTML into a live table whose data comes from a Google Sheets tab via the Visualization API (`/gviz/tq`). You provide:

* A **root element** with the spreadsheet ID
* Minimal **header** and **row/cell** templates
* Optional **search**, **sort**, and **pagination** hooks

The script fetches the Sheet, parses the first row as column labels, and renders rows client‑side.

---

## Quick Start

1. Share the Google Sheet tab so it’s accessible **without authentication**:

   * **General access → Anyone with the link → Viewer** (recommended), or
   * "Publish to the web" (snapshot; sometimes delayed).

2. Add the widget to your page:

```html
<div google-spreadsheet-id="YOUR_SHEET_ID" spreadsheet-page="1">
  <!-- Header container: exactly ONE direct child (template) -->
  <div spreadsheet="header-container">
    <div class="header">
      <button spreadsheet-sorter-element="true" class="sorter">
        <span class="label"></span>
      </button>
    </div>
  </div>

  <!-- Body container: exactly ONE row, and inside it exactly ONE cell (templates) -->
  <div spreadsheet="cell-container">
    <div class="row">
      <div class="cell"></div>
    </div>
  </div>

  <!-- Optional: pagination UI -->
  <div class="pagination">
    <div spreadsheet="pages-link-container"><a class="page">1</a></div>
    <button spreadsheet="previous-page">Prev</button>
    <span spreadsheet="current-page">1</span> /
    <span spreadsheet="pages-quantity">1</span>
    <button spreadsheet="next-page">Next</button>
  </div>

  <!-- Optional: empty state -->
  <div spreadsheet="empty">No results</div>
</div>

<!-- Optional search + page size (script will auto-detect) -->
<input type="text" placeholder="Search" />
<select>
  <option value="5">5</option>
  <option value="10">10</option>
  <option value="0">All</option>
</select>

<script src="https://cdn.jsdelivr.net/gh/REVREBEL/rebel-style@main/scripts/google-sheets-min.js"></script>
```

> **Note:** Classes are **purely presentational**. The script only cares about the **attributes** and the **template counts**.

---

## Required Attributes & DOM Shape

* **Root**: `google-spreadsheet-id="<SPREADSHEET_ID>"`
* **Header container**: `[spreadsheet="header-container"]` → **1 (one) direct child** = header cell template

  * A child inside that template with `spreadsheet-sorter-element="true"` becomes the **sortable control**
* **Body container**: `[spreadsheet="cell-container"]` → **1 (one) row** → **1 (one) cell** inside that row
* **Optional**:

  * `[spreadsheet="pages-link-container"]` (its **first child** is cloned for page links)
  * `[spreadsheet="current-page"]`, `[spreadsheet="pages-quantity"]`
  * `[spreadsheet="next-page"]`, `[spreadsheet="previous-page"]`
  * `[spreadsheet="empty"]`
  * `[spreadsheet-page]="1"` (initial page; 1‑based)

**Breakers:**

* Changing attribute names
* Having more/less than **one** child in header container
* Having more/less than **one row** in body container or more than **one cell** in the row template

---

## How Data Is Fetched

The script hits Google’s Visualization API for the active tab:

```
https://docs.google.com/spreadsheets/d/<<ID>>/gviz/tq?tqx=out:json&gid=<<GID>>
```

* `tqx=out:json` → JSON-wrapped response
* (Optional) `tq=` → Query Language, e.g., `tq=select%20*%20limit%205`
* The widget usually targets the first tab (`gid=0`) unless configured otherwise

**Auth:** Not required for public/"anyone with the link" sheets. Private sheets need a proxy (Apps Script / server) or OAuth.

---

## Features

* **Headers**: derived from the sheet’s first row (gviz `table.cols[].label`)
* **Rows**: rendered from `table.rows[].c[]` values
* **Sorting**: click the element marked `spreadsheet-sorter-element="true"` in each header cell; toggles asc/desc
* **Search**: first text `<input>` inside the root acts as a live filter
* **Pagination**: next/prev buttons, page links cloned from `[spreadsheet="pages-link-container"]`, counters for current/total pages

---

## Quirks & Gotchas (Visualization API + Widget)

### 1) First-row inference can hide columns

* The gviz payload includes a schema (`table.cols`), but some client code infers visible columns from the **first data row** (`table.rows[0].c`).
* If your first row has `null`/empty cells (e.g., D is `null`, E is `FALSE` and treated as empty), the renderer may show only the “non-empty” columns.

**Fixes:**

* Ensure the **first data row** has non-empty values in **all intended columns** (numbers present, boolean `TRUE` rather than `FALSE` if the widget treats falsey as empty).
* Reorder rows so the first returned row is “complete.”
* If the widget allows a custom query, return complete rows first: `tq=select%20A,B,C,D,E%20where%20D%20is%20not%20null`.

### 2) `parsedNumHeaders: 0` is normal

* gviz often reports `"parsedNumHeaders": 0` meaning the response contains data only; headers still live in `table.cols[].label`.
* Don’t rely on this flag to decide whether headers exist; use `table.cols`.

### 3) Dropped columns (labels null)

* gviz drops or null-labels columns when the header cell is empty, merged, or formula-generated as `""`.

**Fixes:**

* Row 1 must be **plain text**, **non-empty**, **unique** headers (no merges, no formulas that can produce empty strings).
* Ensure each column has at least one data cell somewhere.

### 4) Types vs. truthiness

* Numbers and booleans are fine in gviz, but some renderers skip cells that evaluate to **falsey**.

**Workarounds:**

* For the **first data row only**, prefer non-empty strings or `TRUE` to establish the full column set.
* Thereafter, you can use real types.

### 5) Caching/Propagation delays

* "Publish to the web" and `/gviz/tq` may be cached for a few minutes.

**Tips:**

* Add a cache-buster during testing: `&cb=TIMESTAMP`
* Hard refresh / incognito; mind any CDN or site cache

---

## Testing & Debugging

**Inspect the gviz response:**

```text
https://docs.google.com/spreadsheets/d/<<ID>>/gviz/tq?tqx=out:json&gid=0&tq=select%20*%20limit%205
```

* Check `table.cols` → you should see one entry per intended column, each with a non-null `label`.
* Check `table.rows[0].c` → ensure the first row has values for every column you want rendered.

**Common fixes:**

* Make row‑1 headers plain text (no merges, no empty formulas)
* Ensure at least one non-empty value per column
* Reorder rows so a “complete” row comes first
* Bust caches

---

## Using Private Sheets

If the sheet must remain private:

* Create an **Apps Script Web App** that reads the sheet with your credentials and returns JSON (`doGet`), set headers to disable caching if desired.
* Or use a small serverless function (Cloudflare Workers, Vercel, etc.) to call the **Sheets API v4** and emit normalized JSON.
* Point the widget (or your own renderer) at that endpoint instead of `/gviz/tq`.

---

## Accessibility & Styling

* Style with your own classes; the script adds helper classes like `first`, `last`, and may toggle `sort-asc` / `sort-desc` on the sorter.
* For generated page links, target `[spreadsheet-page-link]` and the `.active` class.
* Provide focus styles on header sort controls and interactive pagination elements.

---

## Webflow Tips

* You can rename **any classes** in Webflow; the script relies on **attributes** only.
* Avoid wrapping required template elements in components that change the “first child” semantics the script expects.
* If your table sits inside a Webflow **form**, remove `required` from the search input or prevent default submission on Enter.

---

## Example: Known-good dataset

**Headers (row 1):**

```
Name | Type | Value | Unit | Linked Variable
```

**First data row (row 2):** ensure **all 5** fields are non-empty. For example:

```
Shades Blue/Blue L400 | Color | #496999 | 1 | TRUE
```

Subsequent rows can have real numbers and TRUE/FALSE booleans.

---

## Maintenance Notes

* Prefer building columns from `table.cols` and always rendering `cols.length` cells per row (display empty string for `null`) to avoid first-row inference quirks.
* Consider exposing a `tq` param in the widget to filter/shape data.
* Document your required DOM shape and attributes alongside your component code so designers don’t accidentally break template counts.

---

## Checklist

* [ ] Sheet is public (or published / proxied)
* [ ] Row‑1 headers are plain, unique, non-empty
* [ ] First data row has values in all intended columns
* [ ] No merged header cells; hidden columns disabled while testing
* [ ] DOM has required attributes and exact template counts
* [ ] Cache-busted during testing

---

## References (high level)

* Google Visualization API `/gviz/tq` (Query Language)
* Google Sheets API v4 (alternative via server/proxy)
