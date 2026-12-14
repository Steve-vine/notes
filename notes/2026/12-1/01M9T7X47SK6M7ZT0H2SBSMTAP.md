---
id: 01M9T7X47SK6M7ZT0H2SBSMTAP
created: 2026-12-14T12:19:41.433175Z
updated: 2026-12-14T12:29:18.164144Z
type: task
title: Changing page leaves you at the bottom of the list, on Devices and on lists inside a page, card or window
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2553
sprint: sajrxtp
assignee: steve
label:
- bug
priority: medium
task_status: active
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
