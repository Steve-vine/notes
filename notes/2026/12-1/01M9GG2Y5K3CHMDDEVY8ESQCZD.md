---
id: 01M9GG2Y5K3CHMDDEVY8ESQCZD
created: 2026-12-10T17:30:16.115415Z
updated: 2026-12-10T19:26:19.889915Z
type: task
title: '"Same device?" suggestions: no name-only suggestion when many devices share a generic name (80 "iPhone"s), and none against a gone device the list hides'
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2516
sprint: sajrxtp
comments:
- id: 01M9GN1P4B5M0NPXHWFSFK15AG
  author: Steve Vine
  at: 2026-12-10T18:56:57.995575Z
  text: 'Merged in PR #2509 (10 Dec). A name alone now suggests a pair only when exactly two live devices carry it. The pill''s menu, or the viewer''s text, says so: "the same name, which no other device has" or "a similar name, which no other device has", plus ", but different serial numbers" where that applies. Joins by ID or serial number are unchanged. A gone device is never suggested, either way round. When two pills on a row share a name, each says what tells it apart, as the Merge title does ("PC-07 (serial number SN-B1)"). One effect to know about: three devices sharing a short name (LAPTOP, LAPTOP.corp.local, LAPTOP.lab.local) suggest nothing. No migration and no API change. The staging tick waits for the deploy.'
- id: 01M9GPQEQHX7BYANQB1BQQ8JVE
  author: Steve Vine
  at: 2026-12-10T19:26:19.889698Z
  text: 'Staging check passed (31446d289, 10 Dec ~19:21, E2E Test Company). Suggestions fell from 5,412 to 36, across 72 devices, every one a pair of two devices that alone share a name: phones and Macs listed twice in the directory (old and new records), plus LT-09. The four "iPhone"/"iPhone 15"-style model names that many devices share suggest nothing now. Each E2E-LT-09 live row has exactly one pill, "Same device as E2E-LT-09?" ("the same name, which no other device has"). The gone old SentinelOne record has none. Screenshot: ~/compass-uat/sajrxtp/COM-2516/lt09-rows-after-fixes.png.'
assignee: steve
label:
- bug
priority: medium
task_status: review
---
Found in pre-UAT of COM-2498 on staging edb9fb675 (10 Dec, E2E Test Company, E2E Admin A). Screenshot: ~/compass-uat/sajrxtp/COM-2498/lt09-gone-suggestion.png.

## What's wrong
- **5,412 "Same device?" suggestions** in E2E Test Company, almost all noise. 10,790 of 10,824 suggestion links are "the same name" alone, and 405 of the 444 rows carrying one are phones from the directory: 80 devices are named just "iPhone" and each is offered as the same device as the other 79 (also "iPhone 15" ×43, "MacBook Pro"s, etc.). Nobody will work through that, and the real ones (E2E-LT-09) drown. COM-2498 meant a suggestion for "anything less than certain" between *likely* pairs.
- **A suggestion can point at a gone device the list hides.** E2E-LT-09's SentinelOne row shows two "Same device as E2E-LT-09?" pills; the second ("the same name") is SentinelOne's old record for LT-09, now gone, which the default "Not gone" list doesn't show. The pill looks like a duplicate of the first.

## Done when
- [x] A name alone suggests a pair only when that name is rare (e.g. exactly two devices carry it); a name shared by more (a model name like "iPhone") suggests nothing on the name, though serial/ID joins are unchanged. The threshold is stated on screen where the suggestion is explained.
- [x] A gone device is never suggested against a live one (or, if kept, the pill says it's gone and opens it).
- [x] Two pills on one row name what tells them apart.
- [x] Staging: E2E Test Company's suggestion count falls to the handful that are real, and E2E-LT-09 keeps exactly one suggestion per row.

Independent (no migration, no API change expected).