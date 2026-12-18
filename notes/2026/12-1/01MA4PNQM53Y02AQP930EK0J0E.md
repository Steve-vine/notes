---
id: 01MA4PNQM53Y02AQP930EK0J0E
created: 2026-12-18T13:50:12.101068Z
updated: 2026-12-18T18:02:42.255389Z
type: task
title: A Software entry shows the vulnerabilities and security advisories that affect it, and a known-exploited one on a server we run becomes a vulnerability on that server
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2620
sprint: szastez
comments:
- id: 01MA51G7VW7AFV6J373R675WKT
  author: Steve Vine
  at: 2026-12-18T16:59:26.460568Z
  text: |-
    Done: merged to main in PR #2616 (18 Dec, 16:59). It is not on staging yet; it goes out with the rest of sprint 141. (#2614 was the first PR for this. I closed it because the secret scan flagged a test fixture line, a false positive.)

    What changes for people:
    - A Software entry has a Security tab. It lists the advisories that affect a version installed somewhere, most urgent first, with known exploited marked. Each shows the affected and fixed versions, which servers and devices run an affected version, and which version each one runs.
    - An advisory whose versions can't be compared is listed for a person to decide on Security Feed ▸ Matches. It is never hidden and never raised by itself.
    - Below the advisories are the open vulnerabilities that concern the software. Open in Vulnerabilities goes to the Register filtered to that software.
    - If the software has no Security Feed product linked, the tab says how to link one. If it's marked Not tracked, it says so.
    - A known-exploited advisory now raises a vulnerability by itself when it definitely affects the version installed on a server and states the version that fixes it:
      - one per CVE per server, from the source "Known exploited";
      - checked every hour, and closed as Fixed once the version passes the fix or the software is gone;
      - it follows the "raise exact matches" switch but ignores the minimum severity.
    - A vulnerability names its software. Its page links to the Software entry, and the Register and its bulk actions can filter by it.
    - A technology asset's Software tab marks software with advisories, in red when one is known exploited. The Software register has an "Advisories ▸ Has known-exploited advisories" filter. Polaris can list and filter by all of this.

    ADR 0199 §5–7 records this; it amends ADR 0129 §1.

    On production, Wing FTP (SFT-48 on MPWXPrint) shows CVE-2025-47812 and raises its vulnerability once its names are joined up (COM-2621): a manager merges "Wing FTP · Server" with "Wftpserver · Wing FTP Server" on Product names, or NVD's names for those CVEs are read in.

    Checked, on the tree merged with the rest of the sprint: lint, types, a single migration head, the full unit suite (6,056 passed), the raising, software-advisory and product-name tests, and the register tests alongside COM-2622's new filters. Frontend typecheck, lint and tests pass (100 here; 308 in the builder's run). CI went green. Not yet seen in a browser: that's in the staging check.
- id: 01MA5542PFSRSE0VJ5TE3P1GYF
  author: Steve Vine
  at: 2026-12-18T18:02:42.255112Z
  text: |-
    Pre-UAT on staging (0f011a10d), E2E Test Company, as E2E Admin A: **Passed** (with E2E's FortiOS, PHP and Windows Server standing in for Wing FTP).

    1. SFT-16 FortiOS 7.4.3 ▸ **Security** tab: "Security advisories · 76", "19 known exploited", "16 advisories say no versions Compass can compare: decide on Security Feed ▸ Matches". Each advisory shows severity, affected versions, fixed in, and "1 server on an affected version · E2E pre-UAT 102 web-1: 7.4.3", known exploited first. ✓
    2. Raised by itself: the Register has **24 vulnerabilities from the source "Known exploited"**, all first seen today, one per CVE per server:
       - 5 FortiOS and 2 PHP on web-1;
       - 17 Windows Server 2019 on dc-1.
       Medium ones were raised too, so minimum severity is ignored. ✓
       The 14 known-exploited FortiOS advisories that state no versions were listed, not raised and not hidden. ✓
    3. VUL-868 says "Raised by Compass because CISA lists it as exploited and the installed version is one the advisory says is affected. FortiOS 7.4.3; fixed in 7.4.11, 7.6.6". Under Where it names **Software: SFT-16 FortiOS 7.4.3**. Fix by 25 Dec 2026. ✓
    4. The Security tab's "Open vulnerabilities · 5" → **Open in Vulnerabilities** opens the Register showing only those 5 ("Showing those concerning one Software entry. Show all software"). ✓
    5. Software assets ▸ Advisories ▸ **Has known-exploited advisories** lists FortiOS, SQL Server 2016, PHP and Windows Server 2019. ✓
    6. AST-32's Software tab marks PHP "54 advisories, 2 known exploited" and FortiOS "60 advisories, 5 known exploited", in red. These count what definitely affects that server, so they're lower than the tab's totals. ✓

    A small thing: Polaris's per-server line gives the raw state ("web-1 7.4.3: versions_not_stated") instead of words. Polaris rewords it, so I've left it.

    Wing FTP itself needs COM-2621's names joined up on production (see that task).

    Screenshots: ~/compass-uat/141/COM-2620/
assignee: steve
label:
- improvement
priority: medium
task_status: review
---
Found by Steve testing Inventory on production (v0.52.0), 2026-12-18.

## What's wrong
Nothing joins a Software entry to the vulnerabilities that affect it:
- A **Software entry's page** says nothing about security. SFT-48 Wing FTP Server (7.3.7 on MPWXPrint) shows no advisories and no vulnerabilities. Meanwhile the Security Feed holds 10 Wing FTP items, including two on CISA's known-exploited list (CVE-2025-47812, remote code execution, likelihood of exploitation 94%; CVE-2025-47813). Both affect every release before 7.4.4.
- **Vulnerabilities on the Register attach to a system only.** You can't ask "what's open against Wing FTP / Visual C++ 2013 / SQL Server 2012 Native Client, and where?"
- **The Security Feed matches advisories to software, but stops at a match.** A known-exploited item that clearly affects a server's installed version becomes nothing on the Register until someone notices it under Security Feed ▸ Matches and raises it by hand. The Wing FTP items that did match read only "Possibly affects us" (1 system), although 7.3.7 is plainly below every fixed version ("before 8.2.8").

The worst case is the one above: an internet-facing service type, known exploited, on a production server, and nothing in Inventory, Vulnerabilities or the asset's page says so.

## What people see after the fix
- **A Software entry has a Security section** showing:
  - the advisories that affect the versions installed, with how many of its servers and devices are on an affected version (most urgent first, known exploited marked)
  - the open vulnerabilities on the Register for this software, wherever they are
- **A technology asset's Software tab** marks each piece of software with open advisories against the version on that server.
- **A known-exploited advisory whose fixed version is above what's installed** raises a vulnerability on each server running it, owned by the system's owner, with the fix-by date from the company's targets. An advisory that doesn't state comparable versions is still listed for a person to decide, as Matches does today; nothing is guessed.
- **A vulnerability on the Register says which Software entry it concerns** where it is a software flaw. "Fixing it" means updating that software, and the entry links back.
- **Filters:** Software can be filtered to "Has known-exploited advisories". Vulnerabilities can be filtered by Software entry.

## Done when
- [ ] SFT-48 Wing FTP Server shows CVE-2025-47812 and CVE-2025-47813 as known exploited and affecting MPWXPrint's 7.3.7, fixed in 7.4.4 (needs the naming fix in the companion task)
- [ ] MPWXPrint gets a vulnerability for each automatically, without anyone raising it by hand
- [ ] The Vulnerabilities register can be filtered to one Software entry, and each software-flaw vulnerability links to its entry
- [ ] An advisory with no comparable version is listed for a person to decide, not raised and not hidden
- [ ] Software ▸ "Has known-exploited advisories" lists Wing FTP

## Notes
- The join already half exists. `SoftwareProductLink` (Security Feed ▸ Products, ADR 0139 §5) ties a Software entry to the feed's vendor:product, and `core/security_feed/matching.py` matches confirmed links against watch lists. What's missing is showing it on the Software entry and the asset, and turning a definite known-exploited match into a Register vulnerability.
- `security_feed_raise_vulnerability` already raises one from a feed item by hand. The automatic version should reuse it and must be idempotent: one vulnerability per item per system, closed when the installed version passes the fixed one.
- `models/vulnerability.py` has no software reference. Adding one is a migration, so this is **on the chain**.
- Probably needs an ADR amendment to 0139 (when a match becomes a vulnerability automatically).
- Depends on the companion naming bug (the same product under four vendor names) for the Wing FTP case to work.
