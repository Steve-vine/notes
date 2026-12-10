---
id: 01M9GPKSK41E5KSV3TEPZN5KRH
created: 2026-12-10T19:24:19.940291Z
updated: 2026-12-10T19:24:21.875896Z
type: task
title: A device window's per-source details don't show a placeholder serial number, make or model ("To Be Filled By O.E.M.")
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2523
sprint: sajrxtp
assignee: steve
label:
- bug
priority: medium
task_status: active
---
Found in Claude's staging check of COM-2515 on staging 31446d289 (10 Dec, E2E Test Company, E2E Admin A). Screenshot: ~/compass-uat/sajrxtp/COM-2511/merged-by-hand.png.

## What's wrong
COM-2515 made a firmware placeholder count as no serial number for joining, the Serial number column, suggestions and titles. But a device's window, under each source's details, still shows what that source stored: LT-09's old SentinelOne record reads **Serial number: To Be Filled By O.E.M.** A live record's stored value is cleared at its next feed run, but a gone record is never read again, so it keeps the placeholder for good.

## Done when
- [ ] Each source's details in a device's window (and in the Devices feed links view) show a placeholder serial number, make or model as for a source that doesn't say ("Doesn't say"), using the one placeholder list (COM-2515).
- [ ] Test: a sighting stored with "To Be Filled By O.E.M." and "System manufacturer" reads as none in the API.
- [ ] Staging: E2E-LT-09's gone SentinelOne record, opened, shows Serial number "Doesn't say".

Independent (no migration, no API shape change).