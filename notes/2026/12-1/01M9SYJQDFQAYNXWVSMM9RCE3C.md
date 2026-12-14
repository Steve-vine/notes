---
id: 01M9SYJQDFQAYNXWVSMM9RCE3C
created: 2026-12-14T09:36:43.439251Z
updated: 2026-12-14T14:16:36.485922Z
type: task
title: '"Workstations run a supported operating system" no longer fails a laptop only because its Windows edition isn''t known; the edition comes from Intune too, if it gives one'
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2549
sprint: sajrxtp
comments:
- id: 01M9TC4KTKQ8GCHR6JKKZ4QAXY
  author: Steve Vine
  at: 2026-12-14T13:33:41.075177Z
  text: |-
    Merged to main in PR #2542 (b47476e0c). Not on staging yet.

    - A laptop whose Windows edition no source names is judged only where every edition agrees: ended for all fails, supported for all passes, anything else couldn't be told. The check's result says why.
    - A failing laptop's note now names its edition: "Windows 11 Pro 24H2: support ended 13 Oct 2026".
    - A Devices feed can send the edition on its own, as "Windows edition".

    Judgement calls:
    - Where only the long-term (LTSC) edition is still supported, an unknown edition fails, and the note says "every edition but LTSC".
    - An edition from a source that no longer has the laptop is used if no other source names one.

    Checked: unit and database tests only.

    Still to read on the real accounts: whether Intune gives the edition (the beta managed device's skuFamily), and what SentinelOne says for MP-38656 and MP-45277. Until something names the edition, fewer laptops will fail and more will read as couldn't be told.
- id: 01M9TEK6W5NDE0QGY6J24N85V2
  author: Steve Vine
  at: 2026-12-14T14:16:36.48567Z
  text: |-
    Pre-UAT on staging c2561d895, E2E Test Company: **Passed**.

    - Ran CHB-42: 28 of 939 fail, and 208 couldn't be told. The result says why for 187 of them, 186 being "Windows 11 24H2: support has ended for Home and Pro, but not Enterprise, and no source says which this is". The other 21 get no reason.
    - E2E-LT-28, whose edition is known, fails with "Windows 11 Enterprise 23H2: support ended 10 Nov 2026".

    I meant E2E-LT-28 to have no edition, but fake Automox names it. COM-2556 corrects that and adds E2E-LT-29 on 24H2. Until the fake data is reloaded, use the directory's own 24H2 laptops for that case.

    **Couldn't check:** whether Intune gives the edition on the real account.

    Screenshots: ~/compass-uat/sajrxtp/COM-2549/
assignee: steve
label:
- bug
priority: medium
task_status: review
---
Found on production (v0.46.0), 14 Dec 2026, while looking at COM-2548. Steve agreed to log it.

## What's wrong
Microsoft supports each Windows release longer for Enterprise and Education than for Home and Pro:

| Release | Home and Pro ended | Enterprise ends |
|---|---|---|
| Windows 11 24H2 | 13 Oct 2026 | 12 Oct 2027 |
| Windows 11 23H2 | 11 Nov 2025 | 10 Nov 2026 (ended) |
| Windows 11 21H2 | 10 Oct 2023 | 8 Oct 2024 (ended) |

When no source names the edition, the check (CHB-42) uses the Home and Pro date and fails the laptop. Only SentinelOne seems to name it, as in "Windows 11 Enterprise". So a laptop missing from SentinelOne can fail for running a release that its edition still has support for.

On 14 Dec, 66 of 1,108 workstations failed and 25 couldn't be told. Of the first 50 failures, 29 run 24H2 and aren't in SentinelOne. Their real edition isn't known: they may be Enterprise.

## What people see
When no source names the edition:
- **Support has ended for every edition:** fails, as now. "Windows 11 23H2: support ended for every edition by 10 Nov 2026".
- **Ended for Home and Pro only:** couldn't be told, not failed. "Windows 11 24H2: support has ended for Home and Pro, but not Enterprise, and no source says which this is".
- **Still supported for every edition:** passes.

When the edition is known, nothing changes. MP-38656 and MP-45277 run 24H2 and are in SentinelOne, so check that their edition really is Home or Pro.

## Check first
- [ ] Whether Intune gives a device's edition. Microsoft Graph's beta managed device is thought to have `skuFamily`; it hasn't been tried on our account. If it does, the Intune feed sends it, with Steve's approval.
- [ ] Whether an edition from a source that no longer lists the laptop can be used. An edition rarely changes, so a last known one is better than none.

## Done when
- [ ] The three cases above, each with its wording.
- [ ] A Devices feed can send the edition on its own, or in the operating system's name as now.
- [ ] The device window shows the edition when it's known (with COM-2548).
- [ ] Windows IoT and LTSC editions keep their own dates.
- [ ] The release notes say the number failing will drop and "couldn't be told" will rise.
- [ ] Support dates on technology assets and in Software don't change.
- [ ] Tests for each case, each edition, and a release whose editions all end on one day.

## Notes
- Goes with COM-2548, which changes the same code: build that first.
- On the chain if the edition needs its own field (a migration and an API change). Without it, independent.
- ADR 0147 §9: no service names in code.
- Code: `core/checks/devices.py` (`_support`, `_supported`), `core/discovery/os_names.py` (`windows_edition`, `windows_client_key`, `longer_support`), `core/feeds/areas.py`, `core/lifecycle.py`.
