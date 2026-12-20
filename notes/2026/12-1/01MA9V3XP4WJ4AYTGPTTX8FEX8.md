---
id: 01MA9V3XP4WJ4AYTGPTTX8FEX8
created: 2026-12-20T13:44:03.524518Z
updated: 2026-12-20T15:15:37.180361Z
type: task
title: 'Inventory ▸ Overview: "Missing patches over time" always shows the whole chosen period, empty before Compass began keeping missing patches, as "Open over time" in Vulnerabilities does'
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2651
sprint: szastez
comments:
- id: 01MA9X5P9EWFDWB6HQZT0A1R99
  author: Steve Vine
  at: 2026-12-20T14:19:58.638669Z
  text: |-
    Built and merged: PR #2641, 20 Dec.

    What changed: "Missing patches over time" on Inventory ▸ Overview, and "Open over time" and "Found and fixed" on Vulnerabilities ▸ Overview, now always span the period chosen (30 days, 90 days, 1 year), from its first day to today. Days before Compass began keeping figures are left empty, with no line and no zero, so the line starts on the day history begins. The "History from …" note is unchanged and explains the gap. Servers / Devices / All keep the same span.
    - "All" still starts on the first kept day: there is no period to fill before history, and three years of empty axis would mislead.
    - "The line starts tomorrow" now shows only when fewer than two days have figures, not merely because the period's first days are empty.
    - Found and fixed's weekly bars already skip days with no figures, so they are unchanged.

    Tests: new tests for the days drawn cover history beginning inside the period (30/90/365 days, empty up to the first kept day), history reaching back past it, "All", never asking for a day before history, and when the empty message shows. The Inventory and Vulnerabilities Overview tests pass.

    What to check (production, after release): Moneypenny ▸ Inventory ▸ Overview ▸ Missing patches over time at 90 days shows 90 days on the axis, empty up to the history date. Do the same at 30 and 365 days, and for Servers, Devices and All.
- id: 01MAA0BJJWH6HPHV55A4SA6QN0
  author: Steve Vine
  at: 2026-12-20T15:15:37.180159Z
  text: |-
    Pre-UAT on staging (0ebcb9987, 20 Dec ~15:15 UTC), E2E Test Company, as E2E Admin A: **Passed**.
    - Inventory ▸ Overview ▸ Missing patches over time, 90 days: the axis runs 22 Sep → 20 Dec 2026. It is empty up to 17 Dec (history from 17 Dec), with the lines from there to today. "History from 17 Dec 2026: Compass kept no record…" sits under it.
    - 30 days: 21 Nov → 20 Dec. 1 year: 21 Dec 2025 → 20 Dec 2026. Both are empty before 17 Dec.
    - All: 17 Dec → 20 Dec, only the kept days, as intended.
    - Servers and Devices at 90 days keep the same 22 Sep → 20 Dec span.
    - Vulnerabilities ▸ Overview ▸ Open over time at 90 days: 22 Sep → 20 Dec. E2E has history for the whole period, so it looks as before.
    Still to see on production: Moneypenny's Inventory chart at 90 days.
    Screenshots: ~/compass-uat/141/COM-2651/
assignee: steve
label:
- improvement
priority: medium
task_status: review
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
