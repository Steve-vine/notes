---
id: 01MBBAY9TKSN2BXJTMR3SEMT7S
created: 2027-01-02T13:55:32.819413Z
updated: 2027-01-02T15:49:28.478764Z
type: task
title: Every list shows it's working while it opens or a filter is being applied
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2855
sprint: svc4rgm
comments:
- id: 01MBBG1EEWP1VFGG0BX6JB0NES
  author: Steve Vine
  at: 2027-01-02T15:24:38.747944Z
  text: |-
    Built and merged (#2827). Full checks green. Not yet seen in a browser: that follows once it's on staging.

    - While a filter, search, sort or page change loads, a wheel and "Updating…" take the place of the count, and the old rows fade and can't be opened or ticked. Filters, headings and pages still work.
    - Opening a list shows the same wheel with "Loading…".
    - Nothing shows for a change quicker than about a third of a second, or for a refresh nobody asked for.
    - A list that can't be read says so and offers Try again. Many used to look empty instead.
    - Every list on the standard frame does this, and a check fails any new one that doesn't.
- id: 01MBBHEX8YR5CVWE5BMF1PC412
  author: Steve Vine
  at: 2027-01-02T15:49:28.478585Z
  text: |-
    Pre-UAT on staging (affb9f40c): Passed. As E2E Admin A in E2E Test Company, with answers held back 1.5 seconds.

    - Opening Technology assets, Devices, the Vulnerabilities Register, Discovered and the Security feed: the wheel with "Loading…" on all five.
    - Search and sort on all but Devices: the wheel with "Updating…", no count, faded rows, then the new rows. Devices searches and sorts in the browser, so it needs no wheel.
    - Changing page on the Register and the Security feed: the same, and clicking an old row did nothing.
    - Coming back to the window: nothing faded.
    - A failed search (all but Devices): "The list couldn't be updated", and Try again brought it back.
    - At normal speed a search showed no wheel on four of the five. Technology assets took about a third of a second, so it showed briefly.

    Not tried in the browser: a screen reader, reduced motion, and filter menus or switches (they use the same path as search).

    Slowest lists: in the small test company the slowest were the Security feed and Technology assets, about a third of a second each. Compass doesn't record how long reads take on production, so I couldn't rank the slow ones there and have logged no tasks for them.

    Screenshots: ~/compass-uat/svc4rgm/COM-2855/.
assignee: steve
label:
- improvement
priority: medium
task_status: review
---
## What's wrong

Raised by Steve while testing production (2 Jan): opening a list, or applying a filter to one, can take a few seconds, and nothing on screen shows that Compass is working.

- **Applying a filter, sorting, searching, changing view or page:** the old rows and the old count stay exactly as they were until the new ones arrive. For those seconds the list looks finished and is showing the wrong answer for the filters above it.
- **Opening a list:** some show grey placeholder rows, some a small grey "Loading…", and some nothing.

## What it should do

- **While a list is updating** because of something the person did (filter, search, sort, view, switch, page, page size):
  - a spinning wheel with "Updating…" shows in the bar above the table, in place of the count, so an old count is never read as the new one;
  - the old rows stay in place, faded, and can't be clicked or ticked until the new ones arrive, so nobody acts on rows the filter is about to remove. Nothing jumps.
  - The filters stay usable: a second change while the first is loading just replaces it.
- **While a list is opening for the first time:** the same wheel with "Loading…" in the table's place, the same on every list.
- **Only if it takes longer than about a third of a second**, so quick changes don't flicker.
- **Not for a refresh in the background** that nobody asked for (coming back to the window, a list refreshing itself): the rows stay as they are.
- If the update fails, the wheel stops and the list says it couldn't update, with Try again. It never leaves old rows looking like the answer.
- A screen reader is told the list is updating and when it's done. With reduced motion set, the wheel doesn't need to spin.

It applies to every list on the standard frame, on a page or in a tab or window, in every area.

## Where (technical)

- Lists keep the last rows while the next load (`placeholderData: keepPreviousData` in about 35 hook files), and almost none uses `isPlaceholderData` (only `vulnerabilities/UnmatchedTab.tsx`, for paging). `isPlaceholderData` is the right signal: true only while the rows on screen belong to an earlier question, false for a background refresh.
- Put it in the kit once: `components/kit/ResultBar.tsx` (the wheel in place of `summary`) and `components/kit/ListTable.tsx` (faded, `aria-busy`, not clickable), ideally through the list frame's shared context (`useListControls`), so a list says it's updating in one place. About 89 files use `ResultBar` and 221 use `ListTable`, including small tables that aren't lists.
- Lists that don't keep the last rows blank to "Loading…" on each filter change; give them the same behaviour.
- Lists that load everything and filter in the browser (Devices, for example) need only the opening state, unless filtering itself is slow: check with a full-size list.
- A list that takes its switches' state from the URL updates the filter before the load starts: check the wheel appears straight away and not after the address changes.
- Add the rule to `brief/information-architecture.md` ▸ Screen conventions, and a check in `screen-conventions.test.ts` so a new list can't miss it.
- Screens only: no API change, so independent of the chain.

This shows the wait and doesn't shorten it. A list that takes several seconds is its own problem: note the slowest ones while testing and log them separately.

## Done when

- On Technology assets, Devices, the Vulnerabilities Register, Discovered and the Security feed, a slow filter, sort, search and page change each show the wheel in the bar and faded rows, then the new rows and count.
- Opening each of those on a slow connection shows the same loading wheel.
- A change that answers quickly shows no flicker.
- Coming back to the window doesn't fade the list.
- A failed update says so and offers Try again.
- Every list on the standard frame does the same, and the conventions test covers it.
