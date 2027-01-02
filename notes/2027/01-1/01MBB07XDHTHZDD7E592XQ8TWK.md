---
id: 01MBB07XDHTHZDD7E592XQ8TWK
created: 2027-01-02T10:48:33.457358Z
updated: 2027-01-02T14:06:11.629487Z
type: task
title: 'Vulnerabilities: a record the device register has replaced brings in no missing patches or vulnerabilities'
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2851
sprint: svc4rgm
comments:
- id: 01MBB2JDEHX4F9VA81KNYBMYJN
  author: Steve Vine
  at: 2027-01-02T11:29:14.705507Z
  text: |-
    Merged: PR #2819.

    **What changed**
    - A laptop's old record that a newer one replaced no longer reports to Vulnerabilities: nothing new comes from it, and it doesn't wait on Unmatched under its old name.
    - Vulnerabilities that only an old record reported close by themselves, saying why. They don't count as fixed, or towards fix times.
    - The feed's preview says how many findings were left out for this reason.

    **On production, after the next release:** MP-58622, MP-53774 and MP-19768's old records should leave Unmatched at the next daily read.

    **Known limit:** two current devices that share one name still report as one target.

    **Checked:** ruff, mypy, type-check and lint clean; 61 frontend tests, the device, feed and vulnerability integration tests, and the full CI run on the PR.
- id: 01MBB6KJ9AWRDB5H2F7F8SQXZ3
  author: Steve Vine
  at: 2027-01-02T12:39:46.730424Z
  text: |-
    Pre-UAT on staging (cbef9d0a4): **Couldn't check yet**

    It shows only after a real daily read of the devices' missing updates, and staging's last one (2 Jan, 10:24) was before this deploy. The feed's preview reads only a sample (4 of 18 groups) and reached none of the old records. The automated tests cover it.

    **For Steve, after the next daily read (due about 10:24 on 3 Jan):** in staging's Test Company, Vulnerabilities ▸ Unmatched should no longer list these old names, which are there today: MP-47641, MP-69489, MP-58622, MP-73065, MPB-13567 and MP-29557. The feed's last run should say how many findings were left out because their record was replaced.
- id: 01MBBA5VFV2YMMHVV5N4RY9WHX
  author: Steve Vine
  at: 2027-01-02T13:42:11.707633Z
  text: 'Production on v0.75.0, 2 Jan: **not provable yet.** Automox''s last daily read (12:39) was before the upgrade (13:12). MP-58622 and MP-53774 are still on Unmatched with one finding each; MP-19768 has nothing open and has gone. Check after the next read, due about 12:39 on 3 Jan.'
- id: 01MBBBHSNDNRXY41GQE5CJNFSP
  author: Steve Vine
  at: 2027-01-02T14:06:11.629304Z
  text: 'Production on v0.75.0, 2 Jan: **Passed.** Steve asked for the Automox read to be run now (started 13:45). Its last run says "433 vulnerabilities updated, 19 findings closed, 19 findings left out (a newer record replaced their device''s)", and none counted as fixed. MP-58622, MP-53774, MP-47641, MP-69489, MP-29557, MP-73065 and MPB-13567 have all left Unmatched, which went from 9 targets to 2.'
assignee: steve
label:
- bug
priority: high
task_status: done
---
## Why
When a laptop is rebuilt or renamed, its patch tool makes a new record and keeps the old one. Inventory ▸ Devices handles this: same source, same serial number, so the older record is "Replaced by a newer record" and counts for nothing (COM-2550). Vulnerabilities doesn't follow that decision. Deleting old records in the source by hand only clears it until the next rebuild.

Seen on production, 2 Jan 2027: serial 3HMQ614 (DEV-1883, MP-53774) has three Automox records, one current and two replaced (one under its old name, MP-58622). Both old names wait on Unmatched with 1 critical each.

## What goes wrong
1. **Unmatched:** an old record's findings have no device to go on, so they wait on Unmatched and come back at every read.
2. **Could count against the laptop (from reading the code, not yet seen on production):** findings are grouped by the machine's name. Where the old and new records share a name, the old record's missing patches can be added to the current laptop's. A target already on the laptop before the rebuild also stays there, and keeps the old record's findings.

## What people should see
- A replaced record's findings are left out of the read: not on Unmatched, and not on the laptop.
- The current record's findings on the same laptop are unchanged, including when both records have the same name.
- What is already open only because of a replaced record closes at the next complete read, saying the record was replaced by a newer one. It must not read as a patch someone installed.
- If the source starts seeing the old record again and Devices makes it a device of its own, its findings come back on that device.
- The feed's last run and its preview say how many findings were left out because their record was replaced.
- It works for any source that has both a Devices feed and a Vulnerabilities feed naming the device. No service is named in code (ADR 0147 §9).

## Technical
- `core/feeds/vulnerabilities.py` `devices_of()` filters on `FleetDeviceMember.replaced.is_(False)`, so a replaced record looks the same as an unknown one and falls through to name matching. It needs to tell the two apart, and `apply()` should drop replaced records **before** `reports_of()`, which groups by (kind, name) and takes the first device found.
- Only drop a record when its ID is a replaced sighting and not also a counted one, through the same integration and account. An ID no Devices feed knows is handled as today.
- A target with nothing left to report closes through `_quiet_targets` / `_close_all`. Check the closing wording and how the SLA figures treat it: COM-2576 (a server that has gone) is the precedent.
- An incomplete read, or a feed that doesn't close what is missing, must still close nothing extra.
- Check the coverage a replaced target gives, and feeds with a scope (`_within_scope`).

## Done when
- Tests on a real Postgres cover: old record under a different name; old and new records with the same name; a target placed on the laptop before the rebuild; the old record seen again; an unknown device ID still goes to Unmatched.
- On staging, a read leaves no replaced record's findings on Unmatched.
- After release, production's Unmatched no longer lists MP-58622, MP-53774 or MP-19768 following the next daily Automox read, with nothing deleted in Automox.
