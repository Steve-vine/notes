---
id: 01MA2GMCS54ZGXPR64CY0PF2QP
created: 2026-12-17T17:26:07.909662Z
updated: 2026-12-17T21:28:36.206879Z
type: task
title: 'Software assets: each one is Approved Yes, No or Exception, set on the entry or when adding it from Discovered, so unapproved software can be filtered and found'
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2601
sprint: szastez
comments:
- id: 01MA2GN86Q43QB5TE68J82AYE0
  author: Steve Vine
  at: 2026-12-17T17:26:35.991506Z
  text: 'Correction to the Notes: the tick boxes on Devices were removed in COM-2561, not "COM-2547''s follow-ups".'
- id: 01MA2V0TW3K5KC9BGE8H1CYN3R
  author: Steve Vine
  at: 2026-12-17T20:27:41.315609Z
  text: |-
    Done. Merged in PR #2595 (62520a691). Not on staging yet: it goes with the rest of this batch.

    What changed
    - Every software asset now says whether it is approved for use: Yes, No or Exception. What is already in the register starts as Not set.
    - An exception needs a reason and may have a last day. Past that day it reads "Exception ended" and counts with No. Who set it and when is shown, and the activity log keeps the old and new answer.
    - It can be set on the form, on several at once (tick the rows, then Set approved: all of them or none), when adding discovered software, on a software rule that adds, and by CSV (columns approved, approved_reason, approved_until). Matching discovered software to an entry never changes it.
    - The register has an Approved column, which sorts, and an Approved filter that takes several choices.
    - The register's On column now counts technology assets and devices, one per line, and opens to name both.
    - On a technology asset's Software tab and a device's software list, anything not approved, or approved by exception, carries a pill.
    - Polaris can set it. The portal only shows it.

    Two things I assumed, for you to confirm
    1. Exception means "not approved in general, but allowed here for a stated reason, optionally until a date".
    2. Existing entries start as Not set, not as Yes.

    The first ones to try it on in production are SFT-102 to SFT-107.

    Technical: migration 1046. ADR 0072 amended.
- id: 01MA2YGC3EGW597NFADHBQ5PQM
  author: Steve Vine
  at: 2026-12-17T21:28:36.20669Z
  text: |-
    Pre-UAT: Passed on staging (0cfe80ff2), E2E Test Company, 17 Dec 2026, with one small fix on its way (COM-2607).

    1. Software assets has an Approved column, an Approved filter (Yes, No, Exception, Not set) and sorts by it. Existing entries all start as Not set.
    2. Ticked SFT-18 and SFT-24 > Set approved > Exception. It can't be saved without a reason ("Say why it is an exception."); an end date is optional. Both then showed Exception.
    3. Set SFT-20 to No; filtering on No lists just that one.
    4. SFT-18's page shows Exception, the reason, "No end date", who set it and when. Its History has "Approved: Not set > Exception" with the reason.
    5. A technology asset's Software tab marks an entry that is an Exception, and can be filtered by Approved.
    6. The On column opens under the row and lists the technology assets.

    Found: the Set approved window ran the chosen software together with commas. It now lists one per line (COM-2607).

    Two things I assumed, for you to confirm: an Exception means "allowed, with a reason and perhaps an end date", and nothing is approved until someone says so.

    Screenshots: ~/compass-uat/sprint-141/COM-2601/
assignee: steve
label:
- feature
priority: high
task_status: review
---
Asked for by Steve on 2026-12-17, while adding software from Discovered on production (v0.51.0).

## What's wrong
The Software register says what the company runs, but not whether it's allowed. ExpressVPN, WaveBrowser and SQL Server 2019 all look the same in the list. There is no way to mark software as not approved, list it, or see which devices and systems still have it.

## What people see after the fix

**The setting**
- Every software asset has **Approved**: **Yes**, **No** or **Exception**.
- **Exception** means it isn't generally approved but is allowed in this case. It needs a reason, and can have an "until" date. *(Claude's assumption, Steve to confirm.)*
- **No** can have a reason, but doesn't need one.
- Entries already in the register, and any added without a choice, read **Not set** until someone decides. Nothing is assumed to be approved. *(Claude's assumption.)*
- The entry's page shows it with any reason and date, who set it and when. Every change is in the activity log.

**Setting it**
- On the software asset's add and edit form.
- For several existing entries at once from the Software assets tab: tick them, then **Set approved**. There are over 110 on production, so one at a time isn't practical.
- When adding from Discovered ▸ Software: on **Add**, and once for all of them on **Add each to Software**.
- On a software rule that adds to the register, so what it adds arrives already decided. A rule that adds a new version of an entry carries that entry's setting over.
- Software matched to an entry takes that entry's setting. Matching never changes it.
- In the CSV import, as an optional column.
- Through Polaris, wherever Polaris can already add or change software.

**Finding unapproved software**
- The Software assets tab has an **Approved** column and filter: Yes, No, Exception, Not set. More than one can be picked.
- With **No** picked, each row shows how many technology assets **and how many devices** it's on, and opens to name them. Much unapproved software is only on laptops, where the technology asset count alone reads 0.
- A technology asset's Software tab and a device's software list show **Not approved** or **Exception** beside the title. The technology asset's tab can be filtered by it.
- An exception past its "until" date reads **Exception ended** and is included when **No** is picked.

## Done when
- [ ] Approved can be set to Yes, No or Exception on an entry, and existing entries read Not set
- [ ] Exception can't be saved without a reason
- [ ] Several entries can be set at once from the Software assets tab
- [ ] It can be set when adding one or several from Discovered ▸ Software, and on a rule that adds software
- [ ] A new version added by a rule takes the setting of the entry it's a version of
- [ ] The Software assets tab filters by Approved, and unapproved software shows the devices it's on as well as the technology assets
- [ ] A technology asset's Software tab and a device's software list mark unapproved software
- [ ] An exception past its date shows as ended and is found with the No filter
- [ ] Changes are in the activity log, with the old and new value
- [ ] The CSV import and Polaris can set it, and Polaris can list unapproved software and where it is

## Notes
- **On the chain:** adds a migration and changes the API.
- Record is `models/software_asset.py`; the form is `SoftwareAssetModal.tsx`; the list is `SoftwareRegister` in `pages/InventoryPage.tsx`. The add flows are `DiscoveredSoftware.tsx`, `SoftwareSuggestions.tsx` and `api/v1/discovered_several.py`. Rules are `models/software_rule.py` and `SoftwareRules.tsx`.
- The Software assets tab has no tick boxes today. They were removed from Devices (COM-2547's follow-ups in this sprint) because they did nothing there; here they'd have a use.
- The register opens on **Deployed**. Check that software found only on devices still shows when the Approved filter is used.
- COM-2599 groups Discovered software by product. Approval is per register entry, but **Add** on a whole product should set it for every version in one go.
- **Discarded** and **Awaiting a decision** software has no approval setting: it isn't in the register. Not approved software should be added and marked **No**, not discarded, or it won't be found.
- Supports control **ASM.12** (unauthorised software found on corporate devices is removed) and CIS 2.3. A check that fails while unapproved software is installed would be a natural follow-up, but isn't part of this task.
- Good first test on production: SFT-102 to SFT-107 (ExpressVPN, VPN Unlimited, ngrok, WaveBrowser, Zoho Assist Unattended Agent, Tftpd32), added on 2026-12-17 for Steve to look into.
