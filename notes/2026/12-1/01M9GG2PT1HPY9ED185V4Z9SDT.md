---
id: 01M9GG2PT1HPY9ED185V4Z9SDT
created: 2026-12-10T17:30:08.577782Z
updated: 2026-12-10T19:26:48.183842Z
type: task
title: Device matching ignores placeholder serial numbers ("To Be Filled By O.E.M.", "Default string"…), so two different laptops never join as one by serial
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2515
sprint: sajrxtp
comments:
- id: 01M9GJ2JYYY24E9GBGHENRVECM
  author: Steve Vine
  at: 2026-12-10T18:05:01.790723Z
  text: 'Merged in PR #2508 (10 Dec). No migration: existing rows read as having no serial number straight away, and the next feed run clears the stored value. Servers and devices now share one placeholder list, which also covers matching servers to assets. A Devices feed stores a placeholder as no serial number. Tests: two "To Be Filled By O.E.M." laptops with different names stay two devices; a real serial beside "Default string" joins by a unique name, and neither shows a serial. The staging tick waits for the deploy. With COM-2516, LT-09''s suggestion now reads "the same name, which no other device has".'
- id: 01M9GPQ8C4QD84979G33Z39GJM
  author: Steve Vine
  at: 2026-12-10T19:26:13.380615Z
  text: 'Staging check passed (31446d289, 10 Dec ~19:21, E2E Test Company, E2E Admin A). E2E-LT-09''s SentinelOne row has an empty Serial number cell, and its pill reads "the same name, which no other device has", with no "different serial numbers". The Merge title names the row "(from Fake SentinelOne …)", not by the placeholder. Screenshot: ~/compass-uat/sajrxtp/COM-2515/lt09-rows-after-fixes.png. One gap found: a device''s window, under the gone SentinelOne record''s own details, still read "Serial number: To Be Filled By O.E.M.". That''s raised as COM-2523 (PR #2515).'
assignee: steve
label:
- bug
priority: high
task_status: review
---
Found in pre-UAT of COM-2498/COM-2509 on staging edb9fb675 (10 Dec, E2E Test Company, E2E Admin A).

## What's wrong
- The fake SentinelOne's E2E-LT-09 reports serial number **"To Be Filled By O.E.M."**, and Inventory ▸ Devices shows it as a real serial: in the Serial number column and in the Merge window's title ("Merge E2E-LT-09 (serial number To Be Filled By O.E.M.) into …").
- Worse, the join treats it as a real serial. One device's join is "certain" on a matching serial (ADR 0195 §3, step 2), so **any two devices reporting the same firmware placeholder would be joined as one device**, from different sources or the same one. White-box PCs and some VMs report these. Compass already keeps a list of these placeholders for servers (Unknown, None, N/A, Default string, To Be Filled By O.E.M., System Serial Number, 0 …) and treats them as saying nothing, but the device join and the "different serial numbers" wording don't use it.

## Done when
- [x] A placeholder serial counts as no serial number everywhere on Devices: never joins, never shown as a serial (the column reads as for a device with none), never makes "different serial numbers" in a suggestion, never names a device in Merge / Not the same / Split titles.
- [x] The same placeholder list as servers, one list.
- [x] Tests: two sightings with "To Be Filled By O.E.M." and different names stay two devices; one with a real serial and one with a placeholder and the same unique name join by name.
- [x] Staging: E2E-LT-09 (SentinelOne) shows no serial number and its suggestion with the serial-number row still reads "the same name" (no "different serial numbers").

Independent unless the join needs a migration to re-evaluate existing rows (then on the chain).

(The device window's per-source details still showing the stored placeholder on a gone record is COM-2523.)