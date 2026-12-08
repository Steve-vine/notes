---
id: 01M9BSAYTHD0FYVT567H2QD6FZ
created: 2026-12-08T21:35:43.953439Z
updated: 2026-12-08T23:00:45.970848Z
type: task
title: 'A check''s item list is the standard list view: the filter bar (search across Item and Detail, Kind, Exception), sortable columns, the Columns button, the bulk-action bar and the page bar'
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2479
sprint: sb9n123
comments:
- id: 01M9BY6N8J6GKAW5KEMW5YNWY9
  author: Steve Vine
  at: 2026-12-08T23:00:45.970683Z
  text: |-
    Merged as PR #2475 (on the chain: new list options on a check, and one new address for Select all; no migration). A check's own page now lists its items as the standard list view:
    - Search across Item and Detail. A Kind filter on checks with a Kind column; an Exception filter (Not excepted, Excepted, Review due, Lapsed, By a rule) on Compass's own checks. Each option shows its count, and Clear filters appears once something is set.
    - "181 items", or "12 of 181 items match" when narrowed; the Columns button, saved per person per check.
    - Every column sorts across all the items, not just the page shown. Dates and numbers sort by value; Never and — go last.
    - Ticking items turns the bar into the bulk-action bar with Create exception. With the whole page ticked, "Select all N" takes every match on every page.
    - Export CSV exports what the list shows, filtered and sorted.
    - Filters and sort are kept in the address, and any change goes back to page 1.
    A check's card on a control's Evidence tab gets the cut-down form (search, Kind, count, sort, bulk bar), each card keeping its own filters. Tested on the server and on screen. Goes to staging with the rest of this batch; pre-UAT follows.
assignee: steve
label:
- improvement
priority: medium
task_status: review
---
Steve, 8 Dec, using production. CHB-4 lists 181 accounts across four pages, and there's no way to find one, narrow the list to the shared mailboxes or guests, or sort it. Steve: "it should be the standard list view already used elsewhere, with filters, sortable columns etc."

## What people see
Every built-in check that lists items, on the check's own page, becomes the **standard list view** Compass uses for its other lists (IA brief: *The filter bar*, *Every list sorts*, *A wide list lets each person choose its columns*, *The page bar*). That covers accounts, servers, technology assets, vulnerabilities and secrets. `vulnerabilities/RegisterTab.tsx` and the Technology register are the models.

**Filter row**
- **Search** comes first: free text matched in **Item** (the name) or **Detail** (address, host…), case ignored.
- **Kind**: one or more kinds, shown only on a list with a Kind column, offering only the kinds in it, each with its count. Examples: Member / Guest / Shared mailbox, or System / Application / Data store. CHB-4 has Kind today; COM-2477 adds it to the other account checks.
- **Exception**: Not excepted / Excepted / Review due / Lapsed / Excepted by rule, each with its count. Shown on Compass's own checks, where items can be excepted (COM-2471/2472).
- **Clear filters** appears once anything is set.
- Filters stay in the page address, so the list you come back to is the list you left.

**Result bar**
- Its words read `181 dormant accounts`, or once narrowed, `12 of 181 match`. They follow the check's own wording where it has one, otherwise `items`.
- The **Columns** button sits at the right on a list wide enough to need it (CHB-4's eight columns do).
  - Each person chooses which columns they see, saved with them.
  - Item can't be hidden.
  - Reset to default brings everything back.
- With items ticked, the result bar becomes the **bulk-action bar**: `3 selected · Select all 12`. **Create exception** and Clear selection go on the right, replacing today's button beside Export. Select all takes every item that matches the filters, on every page.

**Sortable columns**
- Click a heading to sort ascending, click again for descending.
- The sort covers the whole list, not just the page on screen.
- Dates sort as dates, and "Days inactive" as a number.
- Never / Unknown / Not in AD / Not in Entra / — sort last in both directions.
- Kind and the Exception pill sort by meaning, not spelling.
- Columns of buttons (the note button, the tickbox) don't sort.
- The list opens in the check's own order, as now.

**Page bar** (COM-2441, already there)
- It pages the filtered, sorted list, showing position only.
- A filter or sort change goes back to page 1.

**Page actions**: Export CSV stays in the header and exports what's filtered and sorted (everything when nothing is set).

**Item names** keep their link to the account, server or asset, and the whole row follows it, as in other lists.

**On a control's Evidence tab**, the check's card shows the cut-down form other lists in cards use: the search and Kind, plus the result bar with the count. It is keyed per check, so two cards never share a filter.

**Filtering and sorting only change what's shown.** The check's result, its failure count, and the evidence it files are unchanged.

## Done when
- [ ] On CHB-4 on staging:
  - Search "healthmailbox" shows only those accounts and "N of 181 match".
  - Kind = Shared mailbox shows only shared mailboxes.
  - Exception = Not excepted hides the excepted items.
  - Clear filters restores the full list.
- [ ] Sorting by Last AD logon, Days inactive, Kind and Item reorders the whole list across pages, with Never / Unknown / "Not in…" last both ways. Tested server-side per value kind.
- [ ] Columns: hiding Last non-interactive sign-in persists after reload and in another browser. Item can't be hidden. Reset to default restores it. Hiding a sorted column drops the sort.
- [ ] Ticking items shows the bulk-action bar. Select all N takes every filtered item across pages, and Create exception applies to them all.
- [ ] Export CSV gives the filtered, sorted rows.
- [ ] The same view works on a servers check (e.g. a CHB-13..35 one), an assets check (CHB-7..10), CHB-11 and CHB-12. Each shows Kind only where it has a Kind column.
- [ ] The Evidence-tab card shows the cut-down bar, and two cards on one control filter independently.
- [ ] `screen-conventions.test.ts` passes with no new escapes beyond the tickbox and button columns. The Browser smoke is updated.

## Notes (implementation)
- **On the chain.** Items are paged by the server, so filtering, sorting and Select all must also happen server-side.
  - `GET /checks/{key}?company=&offset=&limit=` (`api/v1/checks.py`) and `export_check_items` (~line 653) gain `q`, `kind` (repeatable), `exception` (repeatable), `order_by` and `direction`.
  - They filter and sort **before** offset/limit. `items_total` is the filtered count; add the unfiltered total, and the per-option counts for Kind and Exception.
  - Regenerate schema.d.ts.
- **Sort values.** Fact values are display strings today ("6 Nov 2025", "1,308", "Never"). Give each fact a typed sort value alongside its label (date / number / text / rank, null for Never/Unknown/Not in…) so the server can sort correctly. This applies to evidence filed from now on; older filed evidence isn't re-sorted.
- **Resolution.** Item names and details are resolved at read time from the CheckItem id: resolve, then filter, sort and page.
- **Select all.** Either the exception-create endpoint (COM-2471) takes the filter instead of ids, or the list endpoint returns all matching ids for the selection. Choose one and say which in the PR.
- **Frontend**: `ListFilters` / `FilterBar` / `FilterButton` / `ResultBar` + `ResultCount` + `selection` / `ColumnsButton` + `useListColumns` (list name `checks.<check key>`) / `SortableTh` with the server-side `SortState`/`toggleSort` / `PageBar`, around `CheckItemsTable` (`app/frontend/src/checks/CheckItemsTable.tsx`) in CheckDetailPage. The Evidence-tab card (BuiltInCheckRow) gets the cut-down form. State goes in `useQueryState`.
- Builds on COM-2477 for Kind on the other account checks, with no per-check code.
