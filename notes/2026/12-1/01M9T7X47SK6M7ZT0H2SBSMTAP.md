---
id: 01M9T7X47SK6M7ZT0H2SBSMTAP
created: 2026-12-14T12:19:41.433175Z
updated: 2026-12-14T14:20:54.489661Z
type: task
title: Changing page leaves you at the bottom of the list, on Devices and on lists inside a page, card or window
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2553
sprint: sajrxtp
comments:
- id: 01M9T9Z5WQGRZPFRB9PMWJ3T3V
  author: Steve Vine
  at: 2026-12-14T12:55:45.815349Z
  text: |-
    Merged to main in PR #2540, with COM-2552. Not on staging yet.

    Checked in a browser, running this build against staging's data in E2E Test Company, desktop and phone:
    - Devices: Next, Previous and Per page each start at the first row, and the page bar stays at the bottom.
    - A check's items: Next brings the top of the list into view.
    - Back lands in the same place with and without this change. On Vulnerabilities that isn't exactly where you were: scrolled to 700, it came back to 213 on a desktop and 983 on a phone. Today's build does the same, so it's not from this change.

    Covered by tests, not in a browser: lists in a card or window, and the rule that fails a page bar placed among its rows.
- id: 01M9TEK177S5WKRHZKBTG6G4SK
  author: Steve Vine
  at: 2026-12-14T14:16:30.695261Z
  text: |-
    Pre-UAT on staging c2561d895, E2E Test Company: **Passed** on Devices.

    From the bottom of the list, Next and Previous each showed the new page from its first row, on desktop and phone. The page bar stayed at the bottom. Changing Per page did the same.

    A check's items and Back were checked before the deploy, running this build against staging's data, and not again since. Lists in a card or window are only tested automatically.

    Screenshots: ~/compass-uat/sajrxtp/COM-2553/
- id: 01M9TEV2TSRJKHNFKNHS57F8NT
  author: Steve Vine
  at: 2026-12-14T14:20:54.489425Z
  text: |-
    Testing session, staging c2561d895, 14 Dec: **Passed**, including a check's items after the deploy.

    - Devices, 1440 x 900: from the bottom, Next and Previous each start at the first row. Per page 50 to 100 does too. The page bar stays put.
    - Devices, phone width: Next starts at the first row.
    - A check's items (Workstations report in, Workstations run EDR): from the bottom, Next brings the new page's first row into view.

    Not checked: lists in a card or window.

    Seen along the way, older than this task (COM-787): a page opened from its address starts where the last page opened that way was left. `trail.ts` keeps scroll positions in sessionStorage under React Router's "default" key, which every first load shares. Trails already avoid that key; scroll positions don't. Not logged as a task.
assignee: steve
label:
- bug
priority: medium
task_status: review
---
Reported by Steve on production (v0.47.0), 14 Dec 2026, who suspected every list. Checked on staging (`e3984062c`) in E2E Test Company.

## What's wrong
Press Next at the bottom of page 1 and you're at the bottom of page 2. It should show page 2 from its first row.

Tested by scrolling to the bottom and pressing Next:
- **Wrong:** Inventory ▸ Devices, and a check's items (Everyone has MFA registered, No dormant accounts).
- **Right:** Access ▸ Users and Groups, Vulnerabilities, Activity, Security feed, Audit ▸ Evidence.
- **Not tested:** the other full-page lists. They're built like the ones that work.
- **Not tested, but the code says wrong:** a group's members, a capture's items, copy compare, and Link existing evidence.

## Cause
`PageBar` already goes back to the first row, but only when it sits in `ScreenFrame.Footer`.

- **Devices** puts its page bar inside `ScreenFrame.Body`, under the rows. So it also scrolls away with them, instead of staying at the bottom of the screen as *The page bar* convention says (`brief/information-architecture.md`). It's the only full-page list that does.
- **Lists inside a page, card or window** have no Footer, so `PageBar` never moves them.
- **Per page** never goes back to the top on any list, even though it goes back to page 1: only the page buttons scroll. This is from the code, not tested.

## Fix
- Move Devices' `PageBar` into `ScreenFrame.Footer`.
- Where there's no Footer, bring the list's own first row back into view, without moving the page when it's already showing.
- Do the same when Per page changes.

## Done when
- [ ] On Devices, Next, Previous and a page number each show the new page from its first row, and the page bar stays at the bottom of the screen.
- [ ] The same for lists in a page, card or window: the top of the list comes into view.
- [ ] Changing Per page also starts at the first row, on every list.
- [ ] Back still returns to where you were.
- [ ] The screen-conventions test fails when a `PageBar` is inside `ScreenFrame.Body`.

## Notes
- Independent: front end only, no migration and no API change.
- Build with COM-2552: the same screen and the same scroll area.
