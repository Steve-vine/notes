---
id: 01M91JXDSBV7TDR6GQY6333R41
created: 2026-12-04T22:31:04.747284Z
updated: 2026-12-05T02:47:11.044171Z
type: task
title: Inventory's Technology, Software and Data tabs page with the server filtering and sorting, and Discovered loses its 500 limit
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2440
sprint: s5b5ggc
blocked_by:
- 01M91JWF348K745JQ1T9YENPDH
comments:
- id: 01M91S4J0CWWSGB38RG2Z2M44Q
  author: Steve Vine
  at: 2026-12-05T00:19:49.90028Z
  text: |-
    Built and merged: PR #2439 (f104e831e), 5 Dec. No migration.

    What people now see:
    - Technology, Data and Software each show one page at a time with the standard page bar frozen at the foot (count, Previous, page numbers, Next, Per page 50 / 100 / 200 / 500). The count moved into the bar ("1–50 of 1,234"); the "N technology assets" line above the rows is gone, per the screen conventions.
    - Every filter, the search and every column sort work across the whole register; the Environment, Controlled data and Support chips count across everything. Any filter, search or sort change goes back to page 1.
    - Page, filters, sort and search are in the address, so opening an asset and coming back lands on the same rows. Tab counts come from a small counts read; registers are never loaded whole.
    - Kept working: the Vulnerabilities column and filter, the Info pills (Updates, Agent out of date), Discovered by pills / filter / sort, each person's chosen columns, and Software resting on Deployed with "N not deployed hidden".
    - Discovered pages and sorts on the server: the 500 limit and its "Showing the first…" warning are gone, every resource reachable. A selection covers the rows on screen and clears on a page, filter or sort change. A link naming a resource (from Vulnerabilities ▸ Unmatched) opens it even when it isn't on the page in view.
    - Polaris's technology, software and data asset lists answer 50 at a time with a total: "Showing 1 to 50 of 167: ask for page 2 for the next 50, or narrow it…".

    Notes: the paged reads sit beside the existing whole lists, so other places that pick an asset (DSR, Recertification, Software rules, Add several, delete checks, Runbook cards, the portal, the inventory summary, Polaris's lookups) are unchanged and never silently get page 1. An asset's "Add a source" picker now asks Discovered for up to 2,000 (was 500): still a ceiling, worth a follow-up only if a company ever has more than 2,000 awaiting. No Discovered bulk action takes "everything matching", so no "Select all N" was added.
    Speed (20,000 assets in a test company): default Technology page 16 ms in the database, ~70–115 ms per request; page 300 22 ms; search and name sort ~90–115 ms. Filtering or sorting on values Compass works out (support and the like) is the slow path, ~1.3 s over 16,000 assets. No new index.

    Pre-UAT on staging after deploy: each tab pages with "1–50 of N", Per page 500, counts agree; filters and sorts right across pages and back to page 1; open an asset from page 3 and come back to the same place; Discovered with >500 has no "Showing the first", last page reachable, selection clears on page change, Unmatched's resource link opens; Polaris technology list says "ask for page 2".
- id: 01M921JBY4Z8EFYQC1JVPPJ3DQ
  author: Steve Vine
  at: 2026-12-05T02:47:11.043791Z
  text: |-
    Pre-UAT on staging 1a762fd52 (5 Dec): **Passed for what staging can show; Couldn't check page 2+ on Technology/Software/Data and Polaris's "ask for page 2".**
    Steps (E2E Admin A): Inventory Technology/Software/Data in Test Company, E2E and Demo: chips vs tab counts, filters, sorts, open an asset and Back. Test Company (read only) Discovered: paged to the end, filters/sorts from page 2, opened a resource, ticked rows and changed page. Unmatched's "Add to Inventory" link.
    Seen: no staging company has more than 50 assets (Test 10/0/4, E2E 36/4/19, Demo 17/8/7), so page 2 never appears. E2E Technology chips All 36 / Production 34 / Non-production 2, follow each filter; Name sort both ways; open with filter + sort → Back to the same address. Software and Data chips agree with tab badges. Discovered "1–50 of 221", no "Showing the first…"; breakdowns sum to 221; page 5 "201–221 of 221", Next greyed. "2 selected" clears on page change. Found in PayAsGo2 108; opening a resource on page 2 opens the drawer, closing keeps "51–100 of 108". "Add to Inventory" opens that resource's drawer.
    Note (predates this): E2E Technology's Support "Out of support" filter shows 35 because it counts Not recorded too, while Polaris says 3; the old screen used the same rule.
    Couldn't check: page 2+ on Technology/Software/Data and Polaris's "ask for page 2". Steve: look on production (167 technology assets).
    Screenshots: ~/compass-uat/sprint-136/COM-2440/ (testco-discovered-opened-from-p2, testco-discovered-resource-drawer, testco-unmatched-link-opens-resource, testco-discovered-p3-scrolled, e2e-technology-out-of-support-filter-wrong).png
assignee: steve
label:
- improvement
priority: medium
task_status: review
---
**From Steve, 4 Dec.** "The inventory register won't be far behind" the Vulnerabilities list in slowing down. Page it with the standard page bar.

## Today
- `pages/InventoryPage.tsx:151-153` loads **all** technology, data and software assets (`useContainers`, `useDataAssets`, `useSoftwareAssets`). Each tab filters and sorts in the browser (:657, :913).
  - The page uses `ScreenFrame` Head/Tabs/Panel (:191-245) but no Footer.
  - The APIs (`containers.py:305`, `software_assets.py:245`, `data_assets.py:240`) take only the company and return a bare list.
- **Discovered** (`inventory/discoveredHooks.ts:45-63`, `DiscoveredRegister.tsx:381-385`):
  - the API defaults to `limit=500` (max 2000) with `offset` and returns `{items, total}`;
  - the screen shows "Showing the first {n} of {total}. Narrow the list with the filters…" **with no way to reach the rest.**

## What people see
- **Technology, Software and Data each page** with the standard page bar, frozen at the bottom: "1–50 of 1,234 technology assets", Previous / Next, page numbers, per page. Head, tabs and filters stay put.
- **Every filter, search and column sort works across all assets**, done by the server. So do the filter menus' counts, and summary chips such as overdue reviews, support status and needs completing.
- **Discovered pages the same way.** The 500 limit and its "Showing the first…" warning go; every resource is reachable. Its views (Awaiting a decision / In Inventory / Discarded) and filters (account, kind, region, runs, filed by) page across everything.
- **Opening an asset and coming back** returns to the same page, filters and sort.
- **Places that pick an asset from a list are unaffected.** Pickers for "attach to", "depends on", a vulnerability's system and so on have their own search. Check none of them relied on the tab's full list being loaded.
- **Bulk actions on Discovered** (add each as an asset, discard, a rule like these) act on what's selected; "Select all N that match" where a bulk action already takes everything matching.

## Notes
- API: list endpoints take limit, offset, sort and the filters, and return `{items, total}`; facets for the menus. Discovered's API already pages, so its change is mostly the screen. This changes the API shape, so it joins the chain.
- Polaris's Inventory list tools keep working (`inventory_list_technology_assets` already overflows its answer on production at 167 assets, so give it a limit and "showing N of M").
- Blocked by the standard page bar task.

## Done when
- On staging, with a seeded company of thousands of assets and discovered resources, each tab opens quickly and pages. Filters, sorts and counts are right across the whole set. Every discovered resource is reachable.
- Integration tests cover server paging and totals per list; Vitest covers the tabs' paging.