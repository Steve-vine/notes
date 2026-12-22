---
id: 01MAEZB2ENF4262QV45SKW7DEP
created: 2026-12-22T13:34:04.245937Z
updated: 2026-12-22T14:50:50.997775Z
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
- id: 01MAF3QN7N0GYPA224X9SMCKNH
  author: Steve Vine
  at: 2026-12-22T14:50:50.99725Z
  text: |-
    Pre-UAT recheck: Passed. Staging ee8cc745f, 22 Dec, E2E Test Company, signed in as E2E Admin A.

    Steps: Vulnerabilities ▸ Settings. I switched on "Raise vulnerabilities inferred from installed software" to show the preview, read it, then switched it off again without saving. Save stayed greyed out, and after a reload the switch is still off.

    What the preview says ("Saved now, it would raise"):
    - Totals: "136,170 Confirmed vulnerabilities, 459 Known exploited and 21,705 Possible ones to confirm, across 33 machines (one per CVE per machine), and 0 Out of support, no fix."
    - "None are left to the tools that check the software. No Confirmed findings are waiting for a fix." Both read correctly for none. Only the "none" wording can be seen with this data. The 1 and many wordings aren't shown on staging.
    - Where it comes from:
      - Google · Chrome on 27 machines (at 131.0.6778.140): 129,195 Confirmed and 405 Known exploited
      - Apple · macOS (Operating system) on 5 machines (at 15.2, 14.7.1): 4,101 Confirmed, 54 Known exploited and 2,039 Possible, not counted
      - Microsoft · Microsoft 365 Apps on 23 machines (at 16.0.18227.20162): 2,323 Confirmed and 19,504 Possible, not counted
      - Microsoft · Edge on 1 machine (at 158.0.4370.45): 544 Confirmed and 103 Possible, not counted
      - Microsoft · .NET (Runtime) on 1 machine (at 10.0.15, 8.0.33): 7 Confirmed and 10 Possible, not counted
      - Other products: 49 Possible, not counted

    The arithmetic (every total matches exactly):
    - Confirmed: 129,195 + 4,101 + 2,323 + 544 + 7 = 136,170 ✓
    - Known exploited: 405 + 54 = 459 ✓
    - Possible: 2,039 + 19,504 + 103 + 10 + 49 = 21,705 ✓
    - Microsoft 365 Apps: 2,323 Confirmed + 0 Known exploited = 2,323 ✓ (= 23 machines × 101)

    Notes, not defects:
    - A part that is zero is left out of its line. Chrome has no "Possible", and Microsoft 365 Apps and Edge have no "Known exploited". So the three-part form "N Confirmed, K Known exploited and P Possible, not counted" only shows in full on macOS.
    - Microsoft 365 Apps has 0 Known exploited. So the earlier guess that the gap between the investigation's 99 and the 101 per machine is the Known exploited ones isn't borne out. All 101 per machine are plain Confirmed.

    Screenshot: ~/compass-uat/sprint-144/COM-2693/recheck-01-inferred-preview-where-it-comes-from.png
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