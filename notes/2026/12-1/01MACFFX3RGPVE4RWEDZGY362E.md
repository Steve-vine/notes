---
id: 01MACFFX3RGPVE4RWEDZGY362E
created: 2026-12-21T14:18:36.536092Z
updated: 2026-12-22T10:56:04.254257Z
type: task
title: '[6.2] The register reads by fix ("Update Edge on 40 machines") and groups endpoint findings, stored per machine but shown as one line'
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2680
sprint: shmmcvn
blocked_by:
- 01MACFBDW2BT6CN0J7SHQPCJXH
comments:
- id: 01MACJY5B448PAQD4940TM0JV0
  author: Steve Vine
  at: 2026-12-21T15:18:49.444524Z
  text: 'End of route (stages 5–7): one session, started once both tracks are finished. Not yet assigned.'
- id: 01MADKNDQFK9MAZS3AVCH2Z7FY
  author: Steve Vine
  at: 2026-12-22T00:50:46.127517Z
  text: |-
    Merged: PR #2667, merge commit c2ed73da6. Not on staging yet.

    What changed
    - The Register has Each one · By issue · By fix where the Group by issue switch was. It is remembered for each person, and by issue is still the default.
    - By fix lists each update, KB, or version to move to, e.g. "Update Microsoft Edge to 131.0.2903.70 or later.", "Install KB5139772". Each fix shows:
      - the systems and devices that need it;
      - the CVEs it closes, one per line;
      - its worst severity;
      - how many are open and overdue;
      - the owners, one per line;
      - the earliest fix-by.
    - Fixes are listed most critical first. Clicking one shows the machines behind it, with "Show every fix" to go back.
    - Choose fixes to assign, comment, accept or raise a risk for everything they close.
    - Possible ones show as "+ N possible" beside the open count, never in the counts or the order. Ones that name no fix are counted in a note pointing to By issue.
    - By issue now says devices too ("on 165 devices"). Each machine keeps its own record and closes on its own.
    - Polaris can list the Register by fix, so the first five answer "which five fixes would close the most critical findings?". It can also make a bulk change to everything a fix closes. It has no new tool, so the Vulnerabilities area's tool count is unchanged.

    Calls I made
    - The fix is worked out from what's already recorded, in this order:
      1. the update a finding is keyed on;
      2. the update a source named;
      3. a KB in the title or recommendation;
      4. a recommendation that names a version.
      There is no migration. A spelling like "KB 5139772" and the KB key count as one fix.
    - A group gets one owner and fix-by only where all its open findings share them. Otherwise it lists its owners and shows the earliest fix-by.
    - The By fix view says "systems" and "devices", the Register's own words.

    CI note: the first two runs hit unrelated failures: tests that broke when the run crossed midnight UTC, and a flaky SSH test container. Re-running backend-test turned it green.
- id: 01MAEP9RMYJYZGNPGEJ5AM18E0
  author: Steve Vine
  at: 2026-12-22T10:56:04.25393Z
  text: |-
    Pre-UAT pass, 22 Dec (staging d8ad002dc), E2E Test Company as E2E Admin A: Passed.

    Steps and what I saw:
    - The Register has "Read the Register: Each one · By issue · By fix", with By issue chosen at first. By issue rows read like "SSH Terrapin Prefix Truncation Weakness · 2 systems + company-wide · Critical · 3 of 3".
    - By fix has columns Fix, Worst severity, Needed on, CVEs, Open, Overdue, Owners and Fix by. For example:
      - "Install KB5134640 · Critical · 1 system · CVE-2026-105576 … and 648 more · 653 open · 59 overdue"
      - "Update curl-minimal, libcurl-minimal to 0:7.76.1-44.el9_9.1 or later."
      - "Update FortiOS to 7.0.18 or later."
    - Clicking a fix shows "653 of 916 open vulnerabilities match · Showing what one fix closes: Install KB5134640", with "Show every fix", which returns to all.
    - Each one shows the per-vulnerability rows.

    I didn't see endpoint findings grouped into one line on many machines: E2E has only 2 endpoint findings, on different devices.

    Screenshots: ~/compass-uat/sprint-144/COM-2680/
assignee: steve
label:
- feature
priority: high
task_status: review
---
**Route stage 6: device vulnerabilities live.** Needs [2.1]. Should land with or before [6.1], so the jump in endpoint records arrives in a readable shape.

**Why**
Per-device records multiply: one CVE on 165 laptops is 165 records. People work by fix, not by CVE: one Edge update closes hundreds of CVEs on every machine it reaches.

**Done when**
- A **By fix** view lists each fix (an update, a KB, or a version to move to), with the machines that need it, the CVEs it closes, its worst severity, the earliest fix-by and the owner(s). For example: "Update .NET 8 to 8.0.33 on 161 devices" or "Install KB5143584 on 7 servers". It opens the machines behind it.
- On endpoints, the Register groups by issue by default ("CVE-2026-111497 on 165 devices"), with one owner and fix-by per group where the rules give one. Each machine's record is still kept, so it closes accurately per machine.
- Bulk actions (accept, assign, raise a risk) work on a fix or a group.
- Polaris can answer "what are the five fixes that would close the most critical findings?".