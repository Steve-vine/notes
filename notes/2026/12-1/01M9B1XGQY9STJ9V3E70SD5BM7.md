---
id: 01M9B1XGQY9STJ9V3E70SD5BM7
created: 2026-12-08T14:46:26.30241Z
updated: 2026-12-08T18:18:58.583483Z
type: task
title: A check's item list shows the Note column only when an item in it has a note
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2470
sprint: sb9n123
comments:
- id: 01M9B5W2GKK4ZFMWDCNKSC8QBB
  author: Steve Vine
  at: 2026-12-08T15:55:33.266954Z
  text: |-
    Merged to main in PR #2465 (8 Dec). It will reach staging with the rest of sprint 139's current tasks.

    What changed: a built-in check's item list shows the Note column only when an item on the current list has a note. Otherwise the column is gone, so there's no empty column inviting someone to fill it in. The same goes for the check's card on a control and its own page, on desktop and phone. Export CSV keeps its Note column as before.
- id: 01M9BE2P4QZP8W3AB65HKA5CMY
  author: Steve Vine
  at: 2026-12-08T18:18:58.583249Z
  text: |-
    Pre-UAT, 8 Dec, staging 499401fdd, E2E Test Company, as E2E Admin A: **Passed**.

    - Software in support (CHB-10): all 35 items have a note, and the Note column shows.
    - No dormant accounts (CHB-4): no item has a note, and there's no Note column.

    Couldn't check: a check where only some items have a note, which should show "—" for those without one. No E2E check has that mix. The unit test covers it.

    Screenshots: ~/compass-uat/sb9n123/COM-2470/
assignee: steve
label:
- improvement
priority: medium
task_status: review
---
Found in real use on production (8 Dec): every built-in check's item list has a **Note** column, which reads as something a person should fill in. It's written by Compass alone, to say why one item is listed differently from the rest (for example "has a method registered that policy won't accept" on the MFA check, or how many days past due a secret is). Most checks never write one (CHB-4, for example), so the column is a row of dashes.

## What changes
- The Note column appears only when at least one item in the list being shown has a note. If none do, there's no column header and no dashes.
- The same goes for the phone layout: no empty note line under an item.
- The column header stays "Note". The exceptions task logged alongside this one adds its own separate column and pill, so the two never share a column.

## Done when
- [ ] On a check where no listed item has a note (e.g. CHB-4 today), the list has no Note column.
- [ ] On a check where at least one item has a note (e.g. an MFA check with someone holding a method policy won't accept), the column shows, with "—" for items without one.
- [ ] A vitest covers both cases, on desktop and phone layouts.

## Notes (implementation)
- Independent task: frontend only. `app/frontend/src/checks/CheckItemsTable.tsx` (used by `BuiltInCheckRow.tsx` and `CheckDetailPage.tsx`). Decide on the items being shown, not the whole result.
- Overlaps with COM-2468, which adds per-item columns to CHB-4's list. Whichever lands second rebases.
