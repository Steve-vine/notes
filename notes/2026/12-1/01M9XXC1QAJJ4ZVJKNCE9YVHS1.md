---
id: 01M9XXC1QAJJ4ZVJKNCE9YVHS1
created: 2026-12-15T22:32:33.770899Z
updated: 2026-12-16T02:31:39.340852Z
type: task
title: 'Technology asset ▸ Software tab: the standard list layout, with the header and filters staying put, rows scrolling, and the page bar fixed at the bottom'
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2570
sprint: szastez
blocked_by:
- 01M9XWVW2A4TZ1VA6SDTMSNFWY
comments:
- id: 01M9Y4AFFXV48W3E2W17C7RPZA
  author: Steve Vine
  at: 2026-12-16T00:34:02.365172Z
  text: |-
    Done — merged in PR #2561. Not on staging yet; it goes with the rest of the sprint.

    What people see on a technology asset's Software tab:
    - The page takes the register's frame while Software is open. The header, the tab bar, the views (All / Out of support / …) and the search, plus Add software, stay put. The list scrolls under its column headings, and the page bar is fixed at the bottom ("1–50 of 60", page numbers, Per page).
    - Columns Ref, Software, Publisher, Support and Licences sort. Untouched, out of support comes first.
    - The view, search, sort and page are kept in the address (software, softwareq, software_sort, software_offset). Changing any of them goes back to page 1.
    - Add software sits at the right of the head, outside the filters.
    - Overview and the other card tabs read as before: the frame is only for list tabs.

    The frame is built into the asset page's tab kit, so any later list tab gets it by saying so; Configuration, Patching, Vulnerabilities and Secrets now use it. IA brief: the "list tab" exception added under Screen conventions.

    Checks: a new 60-row test covers the frame, the body table, the footer count, out-of-support first, Page 2, sort back to page 1, and Overview dropping the frame. Technology page, conventions and kit tests pass (186); typecheck and lint clean; CI green.
- id: 01M9YB1V2CGR5K4FS7VR0MBA9J
  author: Steve Vine
  at: 2026-12-16T02:31:39.340653Z
  text: |-
    Pre-UAT on staging afa60011d (E2E Test Company): **Passed.**
    srv-rig-ubuntu (AST-69) ▸ Software:
    - Support views with counts: All 2 · Out of support 0 · Supported 1 · Support not recorded 1 · Not in Software register 1;
    - a search, and sortable Ref / Software · version / Publisher / Support / Licences headings;
    - the page bar fixed at the foot ("1–2 of 2 pieces of software");
    - Add software at the right of the filters.
    Screenshot: ~/compass-uat/sprint-141/COM-2570/
assignee: steve
label:
- improvement
priority: medium
task_status: review
---
Asked for by Steve testing Technology Assets, 15 Dec 2026.

## What's wrong
A technology asset's Software tab shows everything installed in one long table inside an "Installed software" card, with no paging. The page scrolls as a whole, so the views, search and column headings scroll away. A server with 150 pieces of software is one long page. Every other list in Compass (Technology assets, Devices, Discovered, Vulnerabilities…) uses the standard layout: the top stays put, the rows scroll, and the page bar is fixed at the bottom.

## What people see
On a technology asset's **Software** tab:
- **Stays put at the top:** the asset's header, the tab bar, the support views (All · Out of support · Supported · Support not recorded · Not in Software register) and the search, with **Add software** beside them.
- **Scrolls in the middle:** the rows only. The column headings stick to the top of the rows as they scroll.
- **Fixed at the bottom:** the standard page bar, with "1–50 of 163", page numbers, and Per page (the person's size, remembered as on other lists).
- The table is the standard list table, without the "Installed software" card around it. The columns stay the same: Ref, Software · version, Publisher, Support, Licences, and the row actions. The headings sort, and the default order stays as now, out of support first, then by reference.
- The page is in the address under its own key, so a link, refresh or Back lands on the same rows. Changing a view, the search or the sort goes back to page 1.
- The other tabs, Overview, Security, Relationships, Access and History, still scroll whole as they do now.
- Empty states are unchanged: "No software recorded on this technology asset." and "No software matches." in the body, with the bar showing only the count.

## Done when
- [ ] On an asset with more software than one page (e.g. MPATLHVHOST1 on production), the Software tab pages with the bar fixed at the bottom, and the header, tabs, views and search stay put while the rows scroll.
- [ ] Views, search, sort and page all go in the address, and a reload keeps them.
- [ ] Add, edit, remove (and remove with a reason on a decommissioned asset) still work from the rows, and the counts on the views and the tab update.
- [ ] Narrow screens: the bar and the head still fit, as on Devices.
- [ ] `brief/information-architecture.md` updated. Today it says detail pages never freeze their top. Add the exception: an asset page tab that **is** a list uses the register frame (head, scrolling body, fixed bar). Same for the `ScreenFrame` comment.
- [ ] `screen-conventions` passes (the bar isn't inside the body); the Browser smoke still passes the tab.

## Notes
- **Independent**, front end only.
- This changes a written rule. `components/ScreenFrame.tsx` and the IA brief say detail pages don't use the frame. Steve asked for the fixed bar here, so the rule gains a "list tab" exception. Pairs naturally with COM-2569, where the fact tiles leave every tab but Overview, so the frozen head is only header + tabs + filters. Build after 2569.
- Code: `inventory/SoftwareTab.tsx` (`ListFilters` / `Views` / `FilterBar`, then a `Panel` with `ListTable`, rows from `useSoftwareTabRows`, held whole in the browser). Use `ScreenFrame.Head/Body/Footer` with `PageBar`, `usePaging('inventory.assetSoftware')` (own address key, e.g. `software_offset`, as the page already uses `tab`) and `pageRows(rows, paging)`. `securityFeed/feed/FeedTab.tsx` is the worked example and `inventory/devices/DevicesTab.tsx` a tab inside a page. The detail page (`DetailTabs`) needs a way for one tab's panel to take the fixed-height frame.
- Steve may want the same on other list-like tabs later (Security's vulnerabilities, a software asset's Deployed on). Not in this task.
