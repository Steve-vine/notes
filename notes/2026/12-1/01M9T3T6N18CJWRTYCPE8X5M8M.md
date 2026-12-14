---
id: 01M9T3T6N18CJWRTYCPE8X5M8M
created: 2026-12-14T11:08:11.29717Z
updated: 2026-12-14T12:48:48.998398Z
type: task
title: 'Inventory ▸ Devices: when a source has a second record for the same laptop, the newer one replaces the older, instead of leaving two rows'
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2550
sprint: sajrxtp
assignee: steve
label:
- bug
priority: medium
task_status: active
---
Found by Steve on production (v0.47.0), 14 Dec 2026. MP-83442 is one laptop, serial H5QV814, but has two rows in Inventory ▸ Devices.

| Row | Sources | SentinelOne last saw it | EDR |
|---|---|---|---|
| 1 | Entra ID, Automox, Intune, SentinelOne | 7 Dec | Active threats (1) |
| 2 | SentinelOne only | 13 Dec | Protected |

## Why
- SentinelOne's API returned two records for this serial number. The feed closes any record a complete read doesn't return, and its 14 Dec 06:09 UTC read closed neither (1,007 read, 1,007 updated).
- Steve sees only one in the SentinelOne console. Why the two differ isn't known. Reinstalling the agent usually makes a new record, and the old one stays until it's removed.
- Compass never joins two records from one source by itself ("One source's two records are two machines", `inventory_fleet._certain`). It ignores the matching serial number.
- **It doesn't mend itself.** When the old record goes, it still counts as a record from that source, and a placed record isn't placed again. The rows stay apart until someone merges them.

## What it does to the answers
- Row 1 keeps an old agent's answer ("Active threats (1)").
- Row 2 wrongly fails "Workstations are managed" and "Workstations report in".

## What people see
- **Same source, same real serial number, and the older record is gone or was last seen before the newer one first appeared:** one row. The newer record's answers count. The older is listed under Sources as "Replaced by a newer record".
- **Both still being seen:** two rows, as now, with a "Same device?" suggestion that says "the same serial number, two records in SentinelOne".
- **"Not the same" and a person's split** are always kept.

## Done when
- [ ] A reinstalled agent's new record joins the laptop's row without anyone merging.
- [ ] A replaced record's answers (active threats, EDR, patches, last seen) no longer count anywhere: pills, checks, filters, Polaris or the export.
- [ ] Rows already split this way join at the next read, unless a person split them or said they aren't the same.
- [ ] Placeholder serial numbers never join anything, as now.
- [ ] Two laptops with the same name and different serial numbers stay apart (MP-40738, MP-69794).
- [ ] Tests: replaced, both live, old one gone, old one comes back, refused by a person, three records.

## Notes
- Check first: whether the feed sends a first-seen date for each record (SentinelOne's does, from registeredAt). Without one, use when Compass first read it.
- A laptop rebuilt in Intune or Automox may do the same, so the rule is for every source, and no code names a service (ADR 0147 §9).
- Amends ADR 0195 §3.
- Earlier example: MP-95865, two Automox records for one serial after a re-image (COM-2504, 11 Dec), merged by hand.
