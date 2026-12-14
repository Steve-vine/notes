---
id: 01M9T3T6N18CJWRTYCPE8X5M8M
created: 2026-12-14T11:08:11.29717Z
updated: 2026-12-14T14:16:39.445374Z
type: task
title: 'Inventory ▸ Devices: when a source has a second record for the same laptop, the newer one replaces the older, instead of leaving two rows'
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2550
sprint: sajrxtp
comments:
- id: 01M9TC7XY58PV77N7M0PT2KMTT
  author: Steve Vine
  at: 2026-12-14T13:35:29.733493Z
  text: |-
    Merged to main in PR #2543 (c2561d895). Not on staging yet.

    For two records in one source with the same real serial number:
    - If the older is gone, or was last seen before the newer first appeared, they become one row. The newer record's answers count. The older is listed under Sources as "Replaced by a newer record" and counts nowhere.
    - If both are still seen, they stay two rows and each suggests the other. A replaced record that's seen again gets its own row back.
    - A person's split or "Not the same" always stands.
    - Rows already apart join at the next read.

    Worth knowing:
    - Where each row has an Entra ID device of its own, only the replaced record moves. The old Entra ID device keeps its row.
    - Two records merged by hand follow the same rule, so the older one's answers stop counting. That includes MP-83442.
    - If more than four devices share a serial number, none are suggested.

    Checked: database tests for replaced, both live, old one gone, old one comes back, refused by a person, and three records.
- id: 01M9TEK9RN2R9GN15YTNFATHRM
  author: Steve Vine
  at: 2026-12-14T14:16:39.445115Z
  text: |-
    Pre-UAT on staging c2561d895, E2E Test Company: **Passed**.

    - E2E-LT-26 (agent reinstalled): one row, Protected, no active threats. Its older SentinelOne record, which had a threat, is under Sources as "Replaced by a newer record", last seen 7 Dec.
    - E2E-LT-27 (two records, both still seen): two rows, each suggesting the other for "the same serial number, two records in Fake SentinelOne".
    - E2E-LT-09 (placeholder serial number): still not joined.
    - No row disappeared. The list has the four new ones and the 2,125 it had before.

    **Couldn't check here, only tested automatically:** a replaced record that comes back, rows already apart joining at the next read, and a person's split or "Not the same" holding.

    Screenshots: ~/compass-uat/sajrxtp/COM-2550/
assignee: steve
label:
- bug
priority: medium
task_status: review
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
