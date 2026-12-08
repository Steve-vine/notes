---
id: 01M9BSAYTHD0FYVT567H2QD6FZ
created: 2026-12-08T21:35:43.953439Z
updated: 2026-12-08T21:35:46.397097Z
type: task
title: 'A check''s item list gets the standard filter bar: search across Item and Detail, a Kind filter, a count of what''s shown, and the page bar paging the filtered list'
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2479
sprint: sb9n123
assignee: steve
label:
- improvement
priority: medium
task_status: todo
---
Steve, 8 Dec, using production. CHB-4 lists 181 accounts across four pages, and there's no way to find one or to narrow the list to the shared mailboxes or guests.

## What people see
Every built-in check that lists items gets the **standard filter bar** above its item list, the same one other Compass lists use. This covers the accounts, servers, technology assets, vulnerabilities and secrets checks, on the check's own page and on its card on a control's Evidence tab.
- **Search**: free text matched anywhere in **Item** (the name) or **Detail** (address, host…), ignoring case. Enter or typing narrows the list.
- **Kind**: a filter offering the kinds present in this list, e.g. Member / Guest / Shared mailbox, or System / Application / Data store. It appears only on a list that has a Kind column (CHB-4 today; COM-2477 adds Kind to the other account checks). It can pick more than one.
- **Clear** resets both, shown only while something is set.
- A **result count** reads "12 of 181", or the total when nothing is set.
- The **page bar** (COM-2441) pages the filtered list, and changing a filter goes back to page 1.
- The search and filter live in the page address like other lists, so a filtered view can be shared or bookmarked.

Filtering only changes what's shown. The check's result, its count of failures, and the evidence it files are unchanged.

**Export CSV** exports what's filtered, so all of it when nothing is set. **Create exception** (COM-2471) still applies to the items ticked.

On a phone the bar stacks like other lists.

## Done when
- [ ] On CHB-4 on staging, searching "healthmailbox" lists only those accounts with the count "N of 181". Picking Kind = Shared mailbox lists only shared mailboxes. Both together work, and Clear restores the full list.
- [ ] Search matches the Item and Detail columns (case ignored). Tested, including a match only in Detail.
- [ ] The page bar pages the filtered list, and a filter change returns to page 1.
- [ ] The Kind filter appears only where the list has a Kind column, and offers only the kinds in that list.
- [ ] Export CSV gives the filtered rows. Create exception on ticked items is unchanged.
- [ ] The control Evidence-tab card shows the same bar and behaves the same.
- [ ] The screen-conventions test passes and the Browser smoke is updated.

## Notes (implementation)
- **On the chain:** the items endpoint `GET /checks/{key}?company=&offset=&limit=` (`api/v1/checks.py`) gains `q` and `kind` (repeatable) parameters, plus the matching export (`export_check_items`, ~line 653). These filter **before** offset/limit so `items_total` is the filtered count; also return the unfiltered total for "N of M". Regenerate schema.d.ts.
- Item names and details are resolved at read time from the CheckItem id. Resolve, filter, then page, server-side, so a search finds items on any page. Kind comes from the item's Kind fact (COM-2468 / COM-2477).
- Frontend: `ListFilters` + `FilterBar` (search) + `FilterButton` (Kind, multi) + `ResultBar`/`ResultCount` from `components/kit` (COM-2446), above `CheckItemsTable` (`app/frontend/src/checks/CheckItemsTable.tsx`) in both its homes (CheckDetailPage, BuiltInCheckRow). The state goes in `useQueryState`. On the Evidence-tab card, key it per check so two cards don't share a filter.
- Builds on COM-2477 for Kind on the other account checks. Wherever Kind is present, it works without per-check code.
