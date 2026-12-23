---
id: 01MAJ206F0S0SRBYKXE80WWFR8
created: 2026-12-23T18:18:16.928199Z
updated: 2026-12-23T19:42:43.940066Z
type: task
title: 'A Software entry''s Advisories tab says Not patched where the inferred-findings preview says not affected or Possible: .NET 10 at 10.0.15 is compared with the SDK''s fixed versions'
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2706
sprint: shmmcvn
comments:
- id: 01MAJ6TSSC3QQ26THVBF5CNTQD
  author: Steve Vine
  at: 2026-12-23T19:42:42.988626Z
  text: |-
    Built and merged: PR #2693, merge commit a0232cd4c. Not on staging yet.

    Why the screens disagreed
    - The Advisories tab on .NET 10 (SFT-31) checked the server's 10.0.15 against every number the advisory gives. That includes the SDK build numbers (10.0.113, 10.0.402), so it said Not patched. Only catalogue entries were checked the way the preview checks them. A register entry linked to a product was not.
    - The preview didn't clear 10.0.15 for CVE-2026-96237 either. An SDK number in an advisory made the whole advisory "can't compare". The preview counts one finding per advisory per server, and it filed that finding under the server's other copy, 8.0.33. That's why 10.0.15 looked clean.

    What changes
    - The Advisories tab now uses the preview's judgement for a linked entry the catalogue knows: the same release lines, the same advisories and the same decisions. So does a technology asset's Software tab, and so does the Software register's "Has known-exploited advisories" filter.
    - The shared version table now treats .NET SDK build numbers as a family of their own. Where an advisory also gives the runtime's own versions for a release line, those decide. Where it gives only SDK numbers for a line, runtimes on that line stay Possible: can't compare. Other lines aren't affected by them. This is configuration only, with no product named in code.

    What E2E's .NET 10 at 10.0.15 should show after deploy (worked out from the advisories' versions)
    - Patched: CVE-2026-96237, CVE-2026-96238, CVE-2026-96957, CVE-2026-70190.
    - To check: CVE-2026-70161, CVE-2026-70165 and CVE-2026-58649, because they give only SDK numbers for 10.0. CVE-2026-70194, which names a fix for 11.0 only, reads "No fix stated for its release line: possible" or "release line not stated", depending on what earlier advisories fixed.
    - Before, all eight read Not patched and nothing was To check.
    - The tab now also lists the ".NET Core" advisories the preview already counted.
    - .NET 8 at 8.0.33 still reads affected where the runtime's own 8.0 fix is newer, for example CVE-2026-96237 (fixed in 8.0.34).

    Test Company has no .NET register entry, so its tabs don't change. Its inferred-findings preview should show fewer .NET "can't compare" Possibles once it's worked out again after deploy.

    To check on staging: E2E ▸ Inventory ▸ Software ▸ .NET 10 ▸ Advisories. Compare the counts and lines with Vulnerabilities ▸ Settings ▸ the preview's Why for 10.0.15.
assignee: steve
label:
- bug
priority: medium
task_status: review
---
Found in the pre-UAT check on 23 Dec (staging 192c28cae), while checking COM-2705.

**What was seen (E2E Test Company)**
- Inventory ▸ Software ▸ **.NET 10** (SFT-31) ▸ Advisories: Not patched 8, Affected 8, **To check 0**. All eight read "Not patched on 1 of 1 server". The server is mpwxautomate.moneypenny.local, at **10.0.15**.
- One of them is CVE-2026-96237. Its affected versions include "10.0.0 to before 10.0.15", and its Fixed in includes 10.0.15. The server has 10.0.15, yet the window says "1 server on an affected version" and "Not patched". CVE-2026-96238 is the same. CVE-2026-96957 is fixed in 10.0.13 and still reads Not patched.
- The same advisories also name SDK builds ("before 10.0.113", "before 10.0.402"), and it looks as if the tab compares the runtime's 10.0.15 with those.
- Vulnerabilities ▸ Settings ▸ inferred-findings preview, same company, same machine: ".NET (Runtime) on 1 machine (at 10.0.15, 8.0.33)". Why for **10.0.15** shows "4 findings: 4 Possible: no fix stated for this release line", and nothing Confirmed.
- So the two screens disagree about the same server. The preview says nothing is Confirmed, and four advisories are Possible. The tab says eight are Not patched and none are to check. Because of this, the tab never shows COM-2705's "No fix stated for its release line: possible" for this real case.

Screenshots: ~/compass-uat/sprint-144/COM-2705/precheck-02-e2e-dotnet-why.png and precheck-07-e2e-dotnet10-advisories.png.

**Done when**
- A Software entry's Advisories tab judges each installed version the way the preview does. It uses the same version table and release lines, so an SDK build never counts as a runtime's fix.
- For E2E's .NET 10 at 10.0.15: CVE-2026-96237 and -96238 read Patched. The four the preview calls Possible are under To check and read "No fix stated for its release line: possible".
- General, through configuration only, with no product named in code.