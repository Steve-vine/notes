---
id: 01M9GPKSK41E5KSV3TEPZN5KRH
created: 2026-12-10T19:24:19.940291Z
updated: 2026-12-10T20:19:31.54534Z
type: task
title: A device window's per-source details don't show a placeholder serial number, make or model ("To Be Filled By O.E.M.")
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2523
sprint: sajrxtp
comments:
- id: 01M9GSRVJS1KXQKJEM3CC6D8YG
  author: Steve Vine
  at: 2026-12-10T20:19:31.545146Z
  text: |-
    Merged in PR #2515 (10 Dec) and deployed with COM-2521. Staging is now at 52b195edb; the deploy and Browser smoke were green at about 20:18 GMT.

    **The change.** Each source's details in a device's window, and the Devices feed links view, use the COM-2515 placeholder list. A placeholder serial number, make or model reads "Doesn't say". This covers records saved before COM-2515 that no feed run will clear. No migration; stored values are left as they are.

    **Test.** The placeholder test now also stores "To Be Filled By O.E.M." / "System manufacturer" / "System Product Name" straight onto a record, and checks the API returns none for each.

    **Staging check passed** (E2E Test Company, E2E Admin A). Inventory ▸ Devices, Gone from every source, searched E2E-LT-09, and opened the gone SentinelOne record (54ec023b). It reads Serial number "Doesn't say" and Make and model "Doesn't say". Screenshot: ~/compass-uat/sajrxtp/COM-2523/lt09-gone-source-details.png.
assignee: steve
label:
- bug
priority: medium
task_status: review
---
Found in Claude's staging check of COM-2515 on staging 31446d289 (10 Dec, E2E Test Company, E2E Admin A). Screenshot: ~/compass-uat/sajrxtp/COM-2511/merged-by-hand.png.

## What's wrong
COM-2515 made a firmware placeholder count as no serial number for joining, the Serial number column, suggestions and titles. But a device's window, under each source's details, still shows what that source stored: LT-09's old SentinelOne record reads **Serial number: To Be Filled By O.E.M.** A live record's stored value is cleared at its next feed run, but a gone record is never read again, so it keeps the placeholder for good.

## Done when
- [x] Each source's details in a device's window (and in the Devices feed links view) show a placeholder serial number, make or model as for a source that doesn't say ("Doesn't say"), using the one placeholder list (COM-2515).
- [x] Test: a sighting stored with "To Be Filled By O.E.M." and "System manufacturer" reads as none in the API.
- [x] Staging: E2E-LT-09's gone SentinelOne record, opened, shows Serial number "Doesn't say".

Independent (no migration, no API shape change).