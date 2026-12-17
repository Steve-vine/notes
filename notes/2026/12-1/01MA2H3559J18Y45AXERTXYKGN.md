---
id: 01MA2H3559J18Y45AXERTXYKGN
created: 2026-12-17T17:34:11.62536Z
updated: 2026-12-17T18:47:23.646596Z
type: task
title: 'Discovered ▸ Software: the standard page bar, as on Resources, so every item can be reached and sorting covers the whole list, not just the first 500'
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2602
sprint: szastez
comments:
- id: 01MA2N9108F6DJ190BSPYK8KF5
  author: Steve Vine
  at: 2026-12-17T18:47:18.279862Z
  text: |-
    Done: merged as #2590 (30a3fc836), not on staging yet.

    Discovered ▸ Software now has the same page bar as the other lists: how many there are, the page size, and first/previous/next/last.

    - Sorting covers everything that was found, not just the rows on the page.
    - The page, page size and sort are in the address, so a reload or a shared link comes back to the same place.
    - Changing a filter, the search or the sort goes back to page 1.

    No database change. The list's API takes "sort" and "direction".
assignee: steve
label:
- improvement
priority: high
task_status: review
---
Found by Steve testing Inventory on 2026-12-17. Discovered ▸ Resources has paging (COM-2440); Discovered ▸ Software doesn't.

## What's wrong
- The list has no page bar. It shows the first 500 items and says "showing the first 500: narrow the list to see the rest". Production had 3,660 awaiting a decision on 17 December, so without a search or filter most can't be reached.
- **Sorting only sorts those 500.** Sorting by Support ends or On can leave the real first items out.

## What people see after the fix
- The standard bar fixed at the bottom: the count, Previous, page numbers, Next, and Per page (50, 100, 200 or 500, starting at 50 and remembered for each person).
- It's on **Awaiting a decision**, **In Inventory** and **Discarded**. Rules stays as it is.
- Every item can be reached, and the "showing the first 500" message goes. The notes about hidden operating-system packages and device-only software stay.
- Sorting any column sorts the whole list, then shows the page.
- Changing the view, search, a filter, the sort or Per page goes back to page 1. The page is in the address, so a link, refresh or Back returns to the same rows.
- Ticks are for the page on screen, as on Resources: Select all ticks that page, and moving page clears them.
- After a decision empties the last page, the list moves to the last page that has rows, not an empty one.

## Done when
- [ ] The standard page bar is on all three views, with the person's Per page remembered
- [ ] With more than 500 items, the last one can be reached by paging
- [ ] Every sortable column on each view sorts the whole list, including Support ends, On, Software entry, Reason, How, Filed by and Filed
- [ ] View, search, filter, sort and Per page changes go back to page 1, and the page survives a refresh and Back
- [ ] Select all ticks only the page on screen, and moving page clears the selection
- [ ] Deciding everything on the last page doesn't leave an empty list
- [ ] The "showing the first 500" message is gone

## Notes
- Screen: `inventory/DiscoveredSoftware.tsx` (sorts in the browser with `useClientSort`) and `discoveredSoftwareHooks.ts` (sends no limit or offset). Copy `DiscoveredRegister.tsx`: `usePaging('inventory.discovered')`, `PageBar`, `serverSort`. Use a separate name for this list's page size.
- API: `api/v1/discovered_software.py` already takes `limit` (500 by default) and `offset`, but not a sort. It needs `sort` and `direction`, so this **changes the API: on the chain**. No migration expected.
- Some columns are worked out after the rows are read (Support ends, the suggested entry), so check those can sort across the whole list at about 4,000 rows without being slow.
- Polaris's software list calls the same read; its 100 to a page must not change.
- **Order with COM-2599** (one row per product), which rebuilds this list and already asks for paging by product. If that's built first, do both together; if this is first, COM-2599 pages products instead of versions.
- Rules: `brief/information-architecture.md`, the paging section.
