---
id: 01M9AHSH4M8KMJFFHS4RKNFEC6
created: 2026-12-08T10:04:38.420227Z
updated: 2026-12-08T18:18:56.538975Z
type: task
title: No dormant accounts (CHB-4) counts on-premises AD logons and guests, shows each sign-in date, and the Inactive users report agrees with it
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2468
sprint: sb9n123
comments:
- id: 01M9B3J7CPAHTT44WMGX51NMEV
  author: Steve Vine
  at: 2026-12-08T15:15:13.430776Z
  text: |-
    Merged to main in PR #2464 (8 Dec, 15:07). It will reach staging with the rest of sprint 139's current tasks.

    What changed:
    - No dormant accounts now judges each account on the latest of three sign-ins: interactive, non-interactive and on-premises AD logon. AD's date can lag by up to 14 days, so its column reads "approx.".
    - Guests are judged as well as members.
    - An enabled shared mailbox is judged; one with sign-in blocked is left out.
    - An account that neither Entra nor AD has read is left out. It never counts as dormant.
    - Each listed account shows Kind, the three dates and Days inactive, on the check's page and in its Export CSV. A date that was never read says Unknown.
    - With Active Directory alone (no Entra), the check judges on AD logons.
    - The Inactive users report uses the same rule, so it lists exactly the check's accounts, with the same columns.
    - ADR 0132 has an amendment recording this.
- id: 01M9BE2M4TRNFJ162HPSACC4YS
  author: Steve Vine
  at: 2026-12-08T18:18:56.538812Z
  text: |-
    Pre-UAT, 8 Dec, staging 499401fdd, E2E Test Company, as E2E Admin A: **Passed** (one observation).

    Steps and what I saw:
    - On No dormant accounts (CHB-4) I pressed Run now on the new build. It now lists 181 of 1,282 enabled accounts. The columns are Kind, Last interactive sign-in, Last non-interactive sign-in, Last AD logon (approx.) and Days inactive. Values seen include "Never", "Not in AD" and Shared mailbox.
    - The Inactive users report lists the same 181.
    - Observation, not a defect: the report shows every empty date as "Unknown", as all reports do. The check says "Never" or "Not in AD" where they apply. For example, Bottomline reads "Never" on the check and "Unknown" in the report.

    Couldn't check: whether the count matches production. Staging can't see that. Steve, compare CHB-4's count with the Inactive users report on production after the release.

    Screenshots: ~/compass-uat/sb9n123/COM-2468/
assignee: steve
label:
- improvement
priority: medium
task_status: review
---
Found in real use on production (8 Dec): CHB-4 lists 180 of 1,230 enabled accounts as dormant. It reads Entra sign-ins only, judges members only, shows each account with no dates, and the Inactive users report uses a different rule from the check (interactive sign-ins only), so the two give different answers.

## What changes

**One rule for "dormant", used by both the check and the report.** An account is dormant when its most recent activity is older than the dormancy period (90 days by default). Its most recent activity is the latest of:
- its last **interactive** Entra sign-in
- its last **non-interactive** Entra sign-in
- its last **on-premises AD logon** (Active Directory's replicated last-logon date, which AD updates only every 9 to 14 days)

An account with none of these is dormant once it is older than the period, counted from when it was created. An account Compass hasn't read yet is still left out, never assumed dormant.

**Which accounts are judged:**
- every **enabled** account, **members and guests**. A guest whose invitation was never accepted, sent more than 90 days ago, is dormant.
- an account held only in on-premises AD, not synced to Entra, is judged on its AD logon alone.
- a **disabled** account is never judged. In particular, a shared mailbox (or room or booking calendar) whose sign-in is blocked, in Entra or by disabling it in on-premises AD, is not on the list and not in the total. This is already true today; it must stay true, and a test proves it.
- a shared mailbox whose sign-in is **not** blocked is still judged. It is something you can sign in to.

**What the check shows for each dormant account:** name, address, and:
- Kind: Member, Guest or Shared mailbox
- Last interactive sign-in
- Last non-interactive sign-in
- Last AD logon (labelled approximate)
- Days inactive

A date Compass couldn't read shows as Unknown, not as Never. The evidence each run files keeps these same columns, so an auditor reading the capture can see why each account is on it.

The check's description reads "Every enabled account, member or guest, has signed in (to Entra or on-premises AD) within the dormancy period."

**Inactive users report.** Its filter, Days inactive and description use the same rule. It gains a Last AD logon column next to Last sign-in and Last non-interactive sign-in. Its default columns are name, address, kind, days inactive and the three dates. For the same day and threshold, it lists exactly the accounts CHB-4 lists.

## Done when
- [ ] An account that signed in interactively, non-interactively or on-premises within 90 days isn't dormant. One whose latest activity of the three is older than 90 days is. Each case is tested.
- [ ] A guest who signed in within 90 days passes. A guest with no sign-in, created more than 90 days ago, is listed.
- [ ] An account held only in on-premises AD is judged on its AD logon.
- [ ] A shared mailbox with sign-in blocked (disabled) is on neither the check nor the report, nor in either total. A shared mailbox that is still enabled and dormant is on both, with Kind = Shared mailbox.
- [ ] An account not read yet is left out of both, as today.
- [ ] Each listed account shows Kind, the three dates and Days inactive, on screen and in the filed evidence. An unread date says Unknown.
- [ ] The Inactive users report and CHB-4 list the same accounts for the same threshold (a test runs both over the same directory).
- [ ] When the directory is AD only (no Entra), the check judges on AD logons rather than saying it can't see sign-ins.
- [ ] On production, after deploy, the CHB-4 count and the Inactive users report count match.

## Notes (implementation)
- Independent task: no migration expected. The AD last-logon date (`lastLogonTimestamp`) is already read into each account's AD details (`core/account_facts.py`, `AD_TEXT`). Use the same 1601-filetime conversion. Interactive and non-interactive dates come from the hourly sign-in sweep (`tasks/sign_in_sweep.py`).
- The check is `_dormant` in `core/checks/directory.py`. It uses `people()`, which other checks share and which excludes guests: give this check its own population rather than widening `people()`.
- "Observed": an account counts as read if the sign-in sweep has read it **or** it has AD details with the last-logon attribute present. Either source alone is enough to judge it.
- Kind = Shared mailbox when the account's address is one Exchange reports as a shared mailbox (the Shared Mailboxes tab data).
- Report: `_DAYS_INACTIVE` and fields in `reports/catalogue.py`; seeded "Inactive users" definition in `seed/reports.py`. Seed import runs on every deploy (memory: seed-import-runs-every-deploy). Check whether the change reaches a report that already exists in production, and don't overwrite one a person has edited.
- Check-item extra columns: if check items can't carry columns yet, add that generally. Other checks will want it.
- Keep the 7-day minimum threshold. Say on screen that the AD date can lag by up to 14 days.
