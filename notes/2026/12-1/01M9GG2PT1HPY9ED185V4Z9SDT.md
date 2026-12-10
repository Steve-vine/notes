---
id: 01M9GG2PT1HPY9ED185V4Z9SDT
created: 2026-12-10T17:30:08.577782Z
updated: 2026-12-10T17:31:26.10265Z
type: task
title: Device matching ignores placeholder serial numbers ("To Be Filled By O.E.M.", "Default string"…), so two different laptops never join as one by serial
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2515
sprint: sajrxtp
assignee: steve
label:
- bug
priority: high
task_status: active
---
Found in pre-UAT of COM-2498/COM-2509 on staging edb9fb675 (10 Dec, E2E Test Company, E2E Admin A).

## What's wrong
- The fake SentinelOne's E2E-LT-09 reports serial number **"To Be Filled By O.E.M."**, and Inventory ▸ Devices shows it as a real serial: in the Serial number column and in the Merge window's title ("Merge E2E-LT-09 (serial number To Be Filled By O.E.M.) into …").
- Worse, the join treats it as a real serial. One device's join is "certain" on a matching serial (ADR 0195 §3, step 2), so **any two devices reporting the same firmware placeholder would be joined as one device**, from different sources or the same one. White-box PCs and some VMs report these. Compass already keeps a list of these placeholders for servers (Unknown, None, N/A, Default string, To Be Filled By O.E.M., System Serial Number, 0 …) and treats them as saying nothing, but the device join and the "different serial numbers" wording don't use it.

## Done when
- [ ] A placeholder serial counts as no serial number everywhere on Devices: never joins, never shown as a serial (the column reads as for a device with none), never makes "different serial numbers" in a suggestion, never names a device in Merge / Not the same / Split titles.
- [ ] The same placeholder list as servers, one list.
- [ ] Tests: two sightings with "To Be Filled By O.E.M." and different names stay two devices; one with a real serial and one with a placeholder and the same unique name join by name.
- [ ] Staging: E2E-LT-09 (SentinelOne) shows no serial number and its suggestion with the serial-number row still reads "the same name" (no "different serial numbers").

Independent unless the join needs a migration to re-evaluate existing rows (then on the chain).