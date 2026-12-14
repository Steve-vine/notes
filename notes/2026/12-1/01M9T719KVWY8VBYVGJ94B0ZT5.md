---
id: 01M9T719KVWY8VBYVGJ94B0ZT5
created: 2026-12-14T12:04:29.435795Z
updated: 2026-12-14T12:18:45.058162Z
type: task
title: 'Devices: the page has a second scroll bar that scrolls past the list into empty space'
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2552
sprint: sajrxtp
assignee: steve
label:
- bug
priority: medium
task_status: active
---
Reported by Steve on production (v0.47.0), 14 Dec 2026. Reproduced on staging (`e3984062c`) in E2E Test Company.

## What's wrong
On Inventory ▸ Devices the list scrolls in its own area, as it should, but the browser shows its own scroll bar too. Using it moves the whole list off the top and leaves an empty page under the top bar.

To reproduce: open Inventory ▸ Devices with enough rows to scroll, some of them showing a pill with "… ago", and use the browser's outer scroll bar.

Measured with 50 rows in a 1440 × 900 window: the page is 2,617px tall instead of 900px.

## Cause
- A pill with "… ago" carries hidden text for screen readers, "last seen 45 days ago" (`VisuallyHidden` in `inventory/devices/AnswerPill.tsx`). Hidden text like that is positioned absolutely.
- The list's scroll area (`ScreenFrame.Body`) isn't positioned, so it doesn't contain that text. The text is placed against the whole page, at the depth of its row, and stretches the page. The lowest one ended at 2,617px, exactly the page's height.

## Fix
Give `ScreenFrame.Body` `position: relative`. Tried in the live page on staging: the page went back to 900px, the list still scrolled, and its column headings stayed at the top.

Fix it there rather than in the pill, so no other list can have the same fault. The shell's own scrolling pane, used by detail pages, isn't positioned either. `CheckItemsTable` also has hidden text, so check whether that pane needs the same.

## Done when
- [ ] Inventory ▸ Devices has one scroll bar, the list's own, at 25, 50 and 100 rows, on a desktop window and a phone.
- [ ] The column headings still stay put, and the menus, tooltips and column resizing in the list still work.
- [ ] Other lists and the detail pages are checked for the same fault, including a check's items.
- [ ] The Browser smoke fails if a page scrolls beyond its window when its list has its own scroll area. jsdom has no layout, so a unit test can't see this.

## Notes
- Independent: front end only, no migration and no API change.
- Screenshot: `~/compass-uat/sprint-140/devices-page-scroll/scrolled-past-the-list.png`
