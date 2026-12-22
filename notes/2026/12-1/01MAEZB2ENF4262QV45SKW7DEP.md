---
id: 01MAEZB2ENF4262QV45SKW7DEP
created: 2026-12-22T13:34:04.245937Z
updated: 2026-12-22T14:24:21.007116Z
type: task
title: 'Inferred-findings preview: Microsoft 365 Apps reads "2,323 to count" where 99 Confirmed was expected, and one line reads "0 Confirmed ones have no fix yet, so isn''t raised"'
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2693
sprint: shmmcvn
comments:
- id: 01MAF273R4Y7C8PW4S0VDAVAX7
  author: Steve Vine
  at: 2026-12-22T14:24:20.227904Z
  text: |-
    Merged: PR #2681 (ee8cc745f). No migration. A small API change for the preview only. Not on staging yet.

    **Was 2,323 right? Yes. The investigation's 99 was the wrong kind of count.**
    - All 23 E2E laptops with Microsoft 365 Apps run the same build, 16.0.18227.20162. Inventory confirms it.
    - So every laptop gets the same findings: 2,323 = 23 × 101. On each laptop 101 advisories are Confirmed, counting the Known exploited ones.
    - COM-2689's "99 Confirmed" counted advisories. The preview counts findings, one per CVE per machine, so it multiplies by the 23 laptops.
    - The gap between 99 and 101 is most likely the Known exploited advisories, which the investigation listed apart. The new split below will show it.
    - The investigation's "about 1,700 Possible" was off in the same way. The preview's 19,504 Possible = 23 × 848 advisories.

    **What changed in "Where it comes from"**
    - Each product now gives its Confirmed, Known exploited and Possible findings. Possible is labelled "not counted" (it is raised, but has no fix-by date and doesn't count until someone confirms it).
      - Example: "Microsoft · Microsoft 365 Apps on 23 machines (at 16.0.18227.20162): … Confirmed, … Known exploited and 19,504 Possible, not counted".
      - This replaces "2,323 to count, 19,504 Possible".
    - Each finding is counted under one product only. Before, an advisory naming two products on the same machine (Chrome and macOS, say) counted under both, so the products could add up to more than the total. Now it goes under the product whose judgement counts, then the first by name.
    - A new "Other products" line covers everything the top five don't name. The lines now add up exactly to the totals in the sentence above them.

    **The second line now reads correctly for none, one and many:**
    - "None are left to the tools that check the software." / "1 is left …" / "12 are left …"
    - "No Confirmed findings are waiting for a fix." / "1 Confirmed finding has no fix yet, so it isn't raised." / "12 Confirmed findings have no fix yet, so they aren't raised."

    To check after the next deploy:
    1. In E2E Test Company, go to Vulnerabilities ▸ Settings and switch on "Raise vulnerabilities inferred from installed software" to see the preview. Don't save.
    2. Each product's Confirmed and Known exploited figures should add up to the totals line. With Other products, the Possible figures should too.
    3. Microsoft 365 Apps' Confirmed and Known exploited should come to 2,323.
assignee: steve
label:
- bug
priority: medium
task_status: review
---
Found in the pre-UAT recheck on 22 Dec (staging 83a6c5677), E2E Test Company, on COM-2689's preview (Vulnerabilities ▸ Settings ▸ Raise inferred findings).

**What happens**
- **"Where it comes from" lists Microsoft 365 Apps with "2,323 to count".** COM-2689's investigation found 99 Confirmed for it on 23 devices, with about 1,700 more only Possible, which don't count. Either the number is right and the investigation was wrong, or the line counts Possible ones as "to count". People will read it as "these will be raised".
- **The second line has a grammar slip:** "0 Confirmed ones have no fix yet, so isn't raised".

**Done when**
- Each product's "to count" number is exactly the Confirmed findings that would be raised for it, and adds up to the total. Possible findings are shown separately, as "possible, not counted". If the investigation's 99 was wrong, say why in the comment.
- The line reads correctly for 0, 1 and many. For example, "None have no fix yet", "1 Confirmed finding has no fix yet, so it isn't raised", or "12 Confirmed findings have no fix yet, so they aren't raised".