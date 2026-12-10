---
id: 01M9GSWJNCC02WT6C38ACJ6GZ7
created: 2026-12-10T20:21:33.484765Z
updated: 2026-12-10T23:06:35.778815Z
type: task
title: 'Vulnerabilities: a finding with many CVEs shows a short name ("CVE-… and 699 more"); the full list is in its details'
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2525
sprint: sb9n123
comments:
- id: 01M9GV7W1Y53AV2DVBB8Y2PM51
  author: Steve Vine
  at: 2026-12-10T20:45:12.126701Z
  text: |-
    PR #2516 opened (10 Dec ~20:45 GMT), auto-merge on. It's on the chain because the vulnerability's own page gains each CVE's known-exploited mark and Security Feed link.
    - A list of four or more CVEs reads "CVE-A, CVE-B and n more" on one line, with known-exploited first and then the highest scored. This applies to the Register (rows and grouped by issue), a system's Vulnerabilities tab, the asset card, the User Portal and the Security Feed's raise lists. Three or fewer keep today's "CVE-A +2".
    - Grouped by issue: a long-list issue reads by its title, with the contracted CVEs beneath.
    - The vulnerability's page: Details gets a CVEs entry ("700 CVEs, 1 known to be exploited"). Known-exploited come first and are marked; the list folds at 20 behind "Show all", with a search within it and Copy all. Each CVE links to its Security Feed item, else NVD.
    - Search by any CVE and the CSV are unchanged.
    - Polaris: vulnerabilities_list shows five plus cves_more; vulnerabilities_get stays whole.
    - Mail, digests, packs and search results list no CVEs today, so they needed nothing.
    - Worth knowing (already the case, not changed): the Edit details form caps CVEs at 50, so Details can't be saved on a ~700-CVE vulnerability like VUL-37179.
    Checks: ruff, mypy, unit 5,580 passed, integration 100 passed, tsc/eslint/prettier, vitest on the affected screens. Staging is on hold while v0.41.0 is released; pre-UAT follows.
- id: 01M9H3AR6Y3ZSSRTXN37BJKVBN
  author: Steve Vine
  at: 2026-12-10T23:06:35.102406Z
  text: |-
    Pre-UAT: PASSED on staging a3c04fba3 (Browser smoke green, run 48666389624), E2E Test Company, 10 Dec ~23:00 GMT. Screenshots are in ~/compass-uat/sb9n123/COM-2525/.
    Test data: VUL-842 "E2E pre-UAT COM-2525 long CVE list", company-wide, 30 CVEs including CVE-2025-59287 and Log4Shell (CVE-2021-44228).
    - Register: the row reads by its title, with "CVE-2025-59287, CVE-2021-44228 and 28 more" on one line beneath. The two shown are the known-exploited ones.
    - Search by CVE-2026-10023, which isn't among those shown, still finds it.
    - The vulnerability's page:
      - Under the title: "CVE-2025-59287, CVE-2021-44228 and 28 more".
      - Details ▸ CVEs: "30 CVEs, 2 known to be exploited". Both are listed first, marked Known exploited.
      - Folded at 20 behind "Show all 30", with Copy all.
      - "Search these CVEs" for 10023 finds CVE-2026-10023.
      - Each CVE links to its Security Feed item.
    - Polaris: vulnerabilities_list gives the first five plus cves_more: 25.
    Couldn't check in the browser: the asset card, a system's Vulnerabilities tab, the User Portal and the Security Feed's raise lists; they're covered by tests. Worth a look on production: VUL-37179 (~700 CVEs).
    Found along the way, not caused by this task: searching the Register left its filter counts blank. That's logged as COM-2528 and fixed in PR #2520.
assignee: steve
label:
- bug
priority: medium
task_status: review
---
**Found by Steve on production, 10 Dec.** VUL-37179 (MPUSVeeamBR: "2026-09 Cumulative Update … (KB5122882) is not installed", from Automox) carries about 700 CVEs, because a cumulative update fixes them all. Wherever its name is shown with its CVEs, the whole list is shown, which swamps the Register and anything else that lists it. Steve: show a contracted version in the name; opening the vulnerability shows the full list in its details box.

**Done when**
1. Everywhere a vulnerability is listed with its references, a long list is contracted to the **first two** and a count: "CVE-2025-59287, CVE-2026-62706 and 698 more". That covers the Register, both one per row and grouped by issue, a system's Vulnerabilities tab, search results, dashboard and overview lists, mail and digests, exports' list views and printed packs. It is one line, never wrapping. The CVEs shown first are those **known to be exploited** (CISA KEV), then the highest scored, so the line carries the most important ones.
2. **Grouped by issue**: an issue named by such a list reads by its title ("2026-09 Cumulative Update … (KB5122882)"), with the contracted CVEs beneath, not as a 700-CVE heading.
3. **The vulnerability's own page**: its details box shows **every** CVE, with a count ("700 CVEs, 1 known to be exploited"), the known-exploited ones first and marked. The list is folded after the first ~20 behind "Show all 700", easy to search within, and copyable. Each CVE still links to its Security Feed item where Compass has one.
4. Searching the Register by any one of the CVEs still finds the vulnerability, unchanged.
5. **Polaris**: vulnerabilities_list returns the contracted form (the first few plus `more: n`); vulnerabilities_get still returns the full list. That also stops one such finding filling a whole answer.
6. CSV/Excel exports keep the full list in their CVE column. That's data, not display.
7. Tests: contraction at the threshold and above it; known-exploited CVEs sorted first; the full list on the page with Show all; search by a CVE beyond the shown ones; Polaris list vs get.

Independent unless the list API's response shape changes for the contracted form, in which case it joins the chain. Prefer contracting in the screen and keeping the API's list whole, except in Polaris's list tool.