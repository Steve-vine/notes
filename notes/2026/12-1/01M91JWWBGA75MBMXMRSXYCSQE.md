---
id: 01M91JWWBGA75MBMXMRSXYCSQE
created: 2026-12-04T22:30:46.896035Z
updated: 2026-12-04T22:58:28.397806Z
type: task
title: The Vulnerabilities register pages, with filtering, sorting and its counts done by the server
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2438
sprint: s5b5ggc
blocked_by:
- 01M91JWF348K745JQ1T9YENPDH
assignee: steve
label:
- improvement
priority: high
task_status: active
---
**From Steve, 4 Dec.** The Vulnerabilities register is long enough on production (the AWS account added about 65,000 findings) to slow the screen. It should page with the standard page bar.

## Today
- `vulnerabilities/hooks.ts:58-76`: **one request for every vulnerability** (`GET /api/v1/vulnerabilities?company_id&include_logged_in_error`).
- `RegisterTab.tsx`:
  - filters in the browser (`all.filter`) and sorts with `useClientSort` (:145, :188-189);
  - works out the filter menus' counts from the full set (:209-219);
  - renders every row (~:500), with a "by issue" grouped view (:193-198).
- The API already takes `limit` (default and max `_REGISTER_CAP = 10_000`, :150), `offset`, `order` and every filter (`api/v1/vulnerabilities.py:207-229`). It returns a bare list with no total; `GET /vulnerabilities/count` gives `{total}` (COM-2393).

## What people see
- **The register pages with the standard page bar,** frozen at the bottom: "1–50 of 45,521", Previous / Next, page numbers, per page. Its head, tabs and filters stay put; only the rows scroll.
- **Every filter, the search and every column sort behave as now,** but across all vulnerabilities, not just the page shown. Sort first, then page.
- **The filter menus' counts** (by state, severity, source, system, owner…) **are counts of everything that matches**, as now, not of the page.
- **The "by issue" view pages by issue:** "1–50 of 3,210 issues", each issue's own count unchanged.
- **Bulk changes work on everything that matches, not just the page shown:**
  - ticking the header box selects the page;
  - a line then offers **"Select all 45,521 that match"**;
  - the bulk preview and its confirmation say the full number, as they do now;
  - a selection survives moving between pages.
- **Opening a vulnerability and coming back** returns to the same page, filters and sort, from the address.
- **The page loads quickly with 100,000 vulnerabilities:** say under 2 seconds for a page of 50 on staging-sized data.
- Saving the figures as evidence, exports and the Overview's figures are unaffected (they count on the server already). Check none of them relied on the full list being in the browser.

## Notes
- API: the list returns `{items, total}` (or a total alongside) and takes the sort the columns offer. Keep the 10,000 cap only as a page-size ceiling, not a silent truncation.
  - The filter-menu counts come from the server, in one facets call.
  - This changes the API shape, so it joins the chain (OpenAPI/schema.d.ts). Polaris's `vulnerabilities_list` keeps working (check its own limit and paging).
- Bulk "all that match" sends the filters, not thousands of IDs, if the bulk endpoint can take them; otherwise say why in the PR.
- Uses the standard page bar (blocked by that task).

## Done when
- On staging, with a seeded company of many thousands, the register opens on page 1 quickly. Paging, per page, every filter and every sort are right across the whole set.
- The filter counts match the totals.
- "Select all N that match" then a bulk change affects all N, and the preview says N.
- Tests cover server-side filtering, sorting, paging, totals and facets (integration), and the screen's paging and select-all (Vitest).