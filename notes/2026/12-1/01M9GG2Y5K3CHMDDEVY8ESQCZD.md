---
id: 01M9GG2Y5K3CHMDDEVY8ESQCZD
created: 2026-12-10T17:30:16.115415Z
updated: 2026-12-10T17:31:27.074591Z
type: task
title: '"Same device?" suggestions: no name-only suggestion when many devices share a generic name (80 "iPhone"s), and none against a gone device the list hides'
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2516
sprint: sajrxtp
assignee: steve
label:
- bug
priority: medium
task_status: active
---
Found in pre-UAT of COM-2498 on staging edb9fb675 (10 Dec, E2E Test Company, E2E Admin A). Screenshot: ~/compass-uat/sajrxtp/COM-2498/lt09-gone-suggestion.png.

## What's wrong
- **5,412 "Same device?" suggestions** in E2E Test Company, almost all noise. 10,790 of 10,824 suggestion links are "the same name" alone, and 405 of the 444 rows carrying one are phones from the directory: 80 devices are named just "iPhone" and each is offered as the same device as the other 79 (also "iPhone 15" ×43, "MacBook Pro"s, etc.). Nobody will work through that, and the real ones (E2E-LT-09) drown. COM-2498 meant a suggestion for "anything less than certain" between *likely* pairs.
- **A suggestion can point at a gone device the list hides.** E2E-LT-09's SentinelOne row shows two "Same device as E2E-LT-09?" pills; the second ("the same name") is SentinelOne's old record for LT-09, now gone, which the default "Not gone" list doesn't show. The pill looks like a duplicate of the first.

## Done when
- [ ] A name alone suggests a pair only when that name is rare (e.g. exactly two devices carry it); a name shared by more (a model name like "iPhone") suggests nothing on the name, though serial/ID joins are unchanged. The threshold is stated on screen where the suggestion is explained.
- [ ] A gone device is never suggested against a live one (or, if kept, the pill says it's gone and opens it).
- [ ] Two pills on one row name what tells them apart.
- [ ] Staging: E2E Test Company's suggestion count falls to the handful that are real, and E2E-LT-09 keeps exactly one suggestion per row.

Independent (no migration, no API change expected).