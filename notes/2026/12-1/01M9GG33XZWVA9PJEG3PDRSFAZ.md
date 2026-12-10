---
id: 01M9GG33XZWVA9PJEG3PDRSFAZ
created: 2026-12-10T17:30:22.015013Z
updated: 2026-12-10T19:26:24.264935Z
type: task
title: A Devices feed's preview shows every mapped value, including summarised ones (Critical or high missing, Oldest missing patch), not six fixed columns
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2517
sprint: sajrxtp
comments:
- id: 01M9GHDBQB30YSBCYS6MPGD3W4
  author: Steve Vine
  at: 2026-12-10T17:53:26.251417Z
  text: 'Merged in PR #2507 (10 Dec). The preview now shows every slot the feed fills, in the area''s own order; slots nothing filled are left out. The first six are columns, and an item with more has an "N more" button that opens the rest under its row as label and value. Dates read "10 Nov 2026", yes/no as Yes/No, numbers plainly, and a list (Installed software) as a count, "2 entries" or "None"; opened, each entry is listed. A line above the table says "Showing the first 10 of 12 mapped items." Lists say "entries" rather than "titles", because the preview can''t know a list''s subject without naming it per area. The staging tick waits for the next deploy.'
- id: 01M9GPQK08P3T5M36T55YS60AD
  author: Steve Vine
  at: 2026-12-10T19:26:24.264759Z
  text: 'Staging check passed (31446d289, 10 Dec ~19:22, E2E Admin A). The Fake Automox ▸ Devices ▸ Preview reads "Showing the first 10 of 12 mapped items. Open an item to see the rest of what it brings in." Each row has a "10 more" button. E2E-LT-06''s opens to Managed Yes, Missing patches 1, Critical or high missing 1, Oldest missing patch 10 Nov 2026, and the rest. Screenshot: ~/compass-uat/sajrxtp/COM-2517/automox-preview-lt06.png.'
assignee: steve
label:
- bug
priority: medium
task_status: review
---
Found in pre-UAT of COM-2499 on staging edb9fb675 (10 Dec, E2E Test Company, E2E Admin A). Screenshot: ~/compass-uat/sajrxtp/COM-2499/preview.png.

## What's wrong
Admin ▸ Integrations ▸ Fake Automox ▸ Feeds ▸ Devices ▸ Preview says "12 items read, 12 mapped" and shows a table of only six columns: the service's ID, Name, Serial number, Operating system, OS version, Primary user (and only the first 10 rows). The values the summarise rules produce are computed correctly (the preview's own data has E2E-LT-06 at 1 critical or high missing, oldest 10 Nov 2026) but the person approving the feed can't see them — nor Managed, Encrypted, Protected, Missing patches or Installed software. COM-2499's Done-when "Preview shows the summarised values" isn't met on screen.

## Done when
- [x] The Devices preview shows every slot the feed maps (at least the mapped ones), with summarised values shown as values ("1", "10 Nov 2026") and a list slot as a count ("2 titles"), opening per item if wide.
- [x] It says how many items it shows of how many read.
- [x] Staging: the Fake Automox Devices preview shows LT-06 with 1 critical or high missing and oldest 10 Nov.

Independent (frontend; the API already returns the values).