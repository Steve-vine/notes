---
id: 01MAJ206F0S0SRBYKXE80WWFR8
created: 2026-12-23T18:18:16.928199Z
updated: 2026-12-23T20:14:54.06281Z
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
- id: 01MAJ8NQKEP1GBW3MAAB9FDGXH
  author: Steve Vine
  at: 2026-12-23T20:14:54.062611Z
  text: |-
    Pre-UAT check: PASSED, with one new defect logged as COM-2707 (wording and a count; the judgements are right). Staging a0232cd4c, E2E Admin A, 23 Dec 20:07–20:15. Nothing saved. The account is back on E2E Test Company.

    1. E2E ▸ Inventory ▸ Software ▸ .NET 10 (SFT-31) ▸ Advisories
    - Before: Not patched 8, Affected 8, To check 0.
    - After: Not patched 8, Affected 0, To check 8, Patched 116, All 124. The note above the list says "8 advisories say no versions Compass can compare: decide on Security Feed ▸ Matches."
    - Patched ("Patched everywhere: 1 server"): CVE-2026-96237, -96238, -96957 and -70190. CVE-2026-96237 no longer reads Not patched for 10.0.15.
    - To check, each "1 to check" on mpwxautomate.moneypenny.local at 10.0.15:
      · "Versions can't be compared": CVE-2026-70161, -70165 and -58649.
      · "No fix stated for its release line: possible": CVE-2026-50646, -50649, -50650 and -62902. These are the four the preview calls Possible.
      · "Its release line is affected": CVE-2026-70194. The builder expected "No fix stated for its release line: possible" or "release line not stated". See COM-2707.

    2. .NET 8 (SFT-32, 8.0.33)
    - Not patched 13 (Affected 8, To check 5), Patched 111, All 124.
    - CVE-2026-96237 reads "8.0.0 to before 8.0.34", fixed in 8.0.34, "Not patched on 1 of 1 server". That's right.

    3. Agreement with the preview (E2E; "Raise inferred findings" switched on without saving; Work it out again)
    - Totals: 141,608 Confirmed, 459 Known exploited, 21,842 Possible. Before: 141,607, 459 and 21,845.
    - ".NET (Runtime) on 1 machine (at 10.0.15, 8.0.33): 8 Confirmed and 11 Possible".
    - Why, 10.0.15: "4 Possible: no fix stated for this release line", "2 Possible: can't compare". These match the tab's four "No fix stated…" and two of its three "can't compare". The tab's other two, CVE-2026-58649 and -70194, also name 8.0.33. The preview counts one finding per CVE per machine and files those two under 8.0.33.
    - Why, 8.0.33: "8 Confirmed", "4 Possible: release line not stated", "1 Possible: can't compare". That's exactly .NET 8's tab: Affected 8, four "Its release line is affected", and CVE-2026-58649 "Versions can't be compared".
    - So both screens give the same status for every advisory. They differ in one label: the preview's "release line not stated" reads "Its release line is affected" on the tab (COM-2707).
    - Switched it back off and left without saving. After a reload it reads off.

    4. Test Company, read only (switched on without saving; worked out 20:13)
    - Before: 766,944 Confirmed, 1,146 Known exploited, 1,153,264 Possible.
    - After: 766,670 Confirmed, 1,146 Known exploited, 1,149,077 Possible, across 1,209 machines.
    - .NET (Runtime) on 1,154 machines: 8,028 Confirmed, 160 Known exploited, 27,115 Possible. Before: 8,752 Confirmed, 30,837 Possible. That's 724 Confirmed and 3,722 Possible fewer.
    - Other lines now: Chrome 450,316 Confirmed / 492 Known exploited. Edge 273,929 / 374 / 126,951 Possible. macOS 23,466 / 119 / 12,369. Microsoft 365 Apps 10,675 / 969,264 Possible. Other products 256 / 1 / 13,378.
    - I had no earlier per-product figures to compare. The totals mean the other products together gained about 450 Confirmed and lost about 465 Possible.
    - Switched it back off and left without saving. After a reload it reads off.

    5. Elsewhere
    - mpwxautomate.moneypenny.local ▸ Software: .NET 10 reads "1 advisory" and .NET 8 "12 advisories". Clicking "1 advisory" opens a list of 8 Not patched. The badge counts only Affected and "Its release line is affected" (COM-2707).
    - Software register ▸ Advisories ▸ "Has known-exploited advisories": 4 software assets (FortiOS, Microsoft SQL Server 2016 Standard, PHP, Windows Server 2019). .NET isn't listed, which is right: none of its advisories are known exploited. Polaris returns the same 4.

    New defect: COM-2707, the "Its release line is affected" wording, and the server badge counting fewer advisories than the list it opens.

    Screenshots: ~/compass-uat/sprint-144/COM-2706/preuat-01 to preuat-10.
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