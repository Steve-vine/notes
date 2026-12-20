---
id: 01MA9V3XP4WJ4AYTGPTTX8FEX8
created: 2026-12-20T13:44:03.524518Z
updated: 2026-12-20T13:44:15.683662Z
type: task
title: 'Inventory ▸ Overview: "Missing patches over time" always shows the whole chosen period, empty before Compass began keeping missing patches, as "Open over time" in Vulnerabilities does'
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2651
sprint: szastez
assignee: steve
label:
- improvement
priority: medium
task_status: active
---
**Independent** (frontend only: no migration, no API change). Found by Steve testing Inventory on production, 20 Dec 2026.

## What's wrong
Choose 90 days (or any period) on Inventory ▸ Overview ▸ Missing patches over time and the graph doesn't cover 90 days. It starts on the first day Compass kept missing patches (from release) and stretches those few days across the whole width. The period you chose isn't the period you see, and the graph reads as if the estate has always looked like this.

Vulnerabilities ▸ Overview ▸ Open over time shows the whole period because Compass rebuilds its earlier days from each finding's first-seen and fixed dates. Missing patches have no history to rebuild from, so Inventory's line is cut short.

## What people see after the fix
- The graph always spans the period chosen (30 / 90 / 365 days, …), from its first day to today, with the same date axis as Open over time.
- Days before Compass began keeping missing patches are empty: no line, no zero. The line starts on the day history begins.
- The note under the graph still says "History from <date>: Compass kept no record of missing patches before then." So the empty stretch is explained, not mistaken for no missing patches.
- Switching Servers / Devices / All keeps the same span.
- If nothing has been kept yet, the "The line starts tomorrow" message is unchanged.
- Vulnerabilities' Open over time (and Found and fixed) behave the same way when their records don't reach back to the start of the period. For example, a company whose findings only go back a month shows the full 90 days, empty before that month.

## Done when
- [ ] On production's Moneypenny company, Missing patches over time at 90 days shows 90 days on the axis, empty up to the history date, the line from there to today.
- [ ] The same at 30 and 365 days, and with Servers, Devices and All.
- [ ] Open over time in Vulnerabilities looks as it did for a company with enough history, and shows the full period, empty at the start, for one without.
- [ ] Tests cover a period that starts before the first kept day.

## Notes (technical)
- Both graphs fill their days through `everyDay()` in `app/frontend/src/vulnerabilities/severityOverTime.ts`. It starts at `max(first kept day, today − (days − 1))`, which clips the axis to the first record. Start at `today − (days − 1)` regardless, returning `row: null` for days before the first record. `SeverityOverTime` already leaves null days as gaps (`connectNulls` off).
- Callers: `inventory/OverviewTab.tsx` `MissingOverTime` and `vulnerabilities/OverviewTab.tsx` `daily()`, which feeds both Open over time and Found and fixed. Check that Found and fixed's weekly totals still treat null days as nothing found or fixed.
- Check the "empty" state, which today shows when there are no points. It should still show only when nothing at all has been kept, not just because the period's first days are null.
