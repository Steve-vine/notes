---
id: 01M91JWWBGA75MBMXMRSXYCSQE
created: 2026-12-04T22:30:46.896035Z
updated: 2026-12-05T02:47:00.316869Z
type: task
title: The Vulnerabilities register pages, with filtering, sorting and its counts done by the server
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2438
sprint: s5b5ggc
blocked_by:
- 01M91JWF348K745JQ1T9YENPDH
comments:
- id: 01M91VDPH99QAN9QST7Q4F1JAJ
  author: Steve Vine
  at: 2026-12-05T00:59:46.598603Z
  text: |-
    Built and merged: PR #2438 (bcce094a2), 5 Dec 00:59 UTC. No migration (existing indexes suffice).

    What people now see:
    - The Register reads a page at a time with the standard page bar frozen at the bottom: "1–50 of 45,521", Previous / Next, page numbers, Per page. By issue pages by issue: "1–50 of 3,210 issues", each issue's counts as before.
    - Every filter, the search and every column sort apply to all vulnerabilities, sorted before paging; any change goes back to page 1. The filter menus' counts are of everything that matches.
    - Page, filters and sort are in the address: opening a vulnerability and coming back lands on the same page.
    - Bulk: the header box chooses the page, then "Select all N that match"; the bulk preview and confirmation say the full N. Chosen rows stay chosen while paging; changing a filter clears the choice, so a change never reaches rows out of sight.
    - An opened issue loads its own lines (up to 500, then "Show them all"); its Mark fixed / Assign / Comment apply to the whole issue.
    - The Overview's figures, Export CSV (every match, in the Register's order, made by the server) and a technology asset's Security tab no longer read the whole register in the browser. "Save today's figures as evidence" unchanged.
    - Polaris's vulnerabilities list works with the paged answer and, grouped, says when there were more than it read.

    Speed at 100,000 vulnerabilities (local): page of 50 79 ms; offset 40,000 162 ms; sorts 234–513 ms; search 369 ms; filter counts 343 ms; by issue 378 ms (slowest, by issue sorted by source, 1.3 s); Overview 192 ms. All under the 2 s target.

    Notes and choices:
    - **Steve to know:** a very large bulk change is slow: ~20,000 comments/assigns took ~11 s in one all-or-nothing request (done in batches of 1,000 to keep memory low). ~100,000 at once would take nearly a minute and could hit a proxy timeout. "Raise a risk" refuses more than 1,000.
    - The list's ceiling stays 10,000 per page, now with a total; callers that don't ask for a page get what they got before.
    - By-issue Source sort orders by source names, not pen tests by tester and date. An issue's owner is judged per person, so two people with the same name read "Several".
    - With "Select all that match", Polaris isn't told which rows are chosen; with rows or issues chosen it's told their references.

    Pre-UAT on staging after deploy: register opens quickly; Per page, Next, Back to the same page; each filter count equals the bar total once chosen; every column sort, plain and by issue; header box → "Select all N that match" → bulk Comment, preview says N; Export CSV holds every match; Overview figures match the views they link to.
- id: 01M921J1EW2JSDAKTWS1MEDEYP
  author: Steve Vine
  at: 2026-12-05T02:47:00.31661Z
  text: |-
    Pre-UAT on staging 1a762fd52 (5 Dec): **Passed** (one sort fault logged as COM-2444).
    Steps (E2E Admin A): Test Company (read only): Register open timed; filters and their counts; every column sort both ways, plain and By issue; page 3 with filters + sort → open a vulnerability → Back; Export CSV ×3; header box ("Select all" offer only); Overview figures vs their Register views; Polaris vulnerabilities list. E2E Test Company: header box → "Select all 130 that match" → bulk Comment.
    Seen: "1–50 of 6,309" in ~0.6 s; By issue ~0.3 s, "1–50 of 3,173 issues". Filter counts equalled the bar total every time (High 4,500; Medium 1,682; Critical 93; Overdue 5,063; system bstr-staging 3,133, whose severities summed to 3,133…); each filter from page 3 → page 1. Sorts right on page 1 and the last page ("6,301–6,309 of 6,309"; "3,151–3,173 of 3,173 issues"). Back returned to the same address and rows. CSV rows matched totals (93, 3,133, 6,309). "All 50 on this page are chosen. Select all 6,309 that match"; choice survives paging, clears on a filter change. Overview figures matched (Open 6309, Critical and high 4593). E2E: "130 chosen", preview "This changes 130 vulnerabilities.", ~0.15 s, all 130 carry the comment; Back to "101–130 of 130".
    Fault: plain-view Owner sort reads the same both ways (Unassigned always last); By issue reverses. Fix-forward COM-2444.
    Note: Overview figures have no thousands separators (as before).
    Screenshots: ~/compass-uat/sprint-136/COM-2438/ (opened-vuln, testco-register-p4-scrolled, testco-select-page, e2e-select-all-130, e2e-bulk-comment-*, e2e-comment-on-vuln).png
    Left: comment "UAT COM-2438: bulk comment on all 130 that match (pre-UAT, 5 Dec)" on E2E's 130 open vulnerabilities.
assignee: steve
label:
- improvement
priority: high
task_status: review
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