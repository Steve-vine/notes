---
id: 01M91JXDSBV7TDR6GQY6333R41
created: 2026-12-04T22:31:04.747284Z
updated: 2026-12-04T22:58:29.695745Z
type: task
title: Inventory's Technology, Software and Data tabs page with the server filtering and sorting, and Discovered loses its 500 limit
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2440
sprint: s5b5ggc
blocked_by:
- 01M91JWF348K745JQ1T9YENPDH
assignee: steve
label:
- improvement
priority: medium
task_status: active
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