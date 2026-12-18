---
id: 01MA4N67ZV9P4KM44QX1X90MGM
created: 2026-12-18T13:24:15.995708Z
updated: 2026-12-18T18:02:19.401075Z
type: task
title: Software support dates are looked up for well-known products beyond operating systems, databases and runtimes (Microsoft's fixed lifecycle, retired tools, per-release products)
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2619
sprint: szastez
comments:
- id: 01MA4VABB91SDZF2MCF2365YKA
  author: Steve Vine
  at: 2026-12-18T15:11:21.960878Z
  text: |-
    Done: merged to main in PR #2609 (18 Dec). It is not on staging yet; it goes out with the rest of sprint 141.

    What changes for people:
    - Well-known products get their published dates without anyone typing them:
      - Microsoft's fixed lifecycle, by the year in the name: SQL Server parts and tools (Native Client, Database Engine Services, Reporting Services, LocalDB), Visual C++ 2005–2013, Visual Studio and Remote Tools, Office and its components (Office 2003 Web Components included), Lync / Skype for Business Server, Exchange Server.
      - Retired products read Out of support from their retirement date, and the replacement is named: Microsoft Monitoring Agent and omsagent (31 Aug 2024, Azure Monitor Agent); Azure Data Studio (28 Feb 2026, the MSSQL extension for VS Code).
      - Products supported release by release (PowerShell, Commvault, Proxmox VE) are judged per server, by the release installed there.
    - Where an entry's servers run releases with different dates, the entry says "Mixed releases". Its Lifecycle panel lists each release with its dates and how many places run it. The entry reads its soonest-ending release, and each server's Support follows its own release.
    - Evergreen software (Edge, WebView2, VS Code, Chrome, Firefox, Teams, OneDrive, and the 2015–2022 Visual C++ runtime) reads "No published end date (kept up to date by the publisher)" instead of Not recorded.
    - Dates typed by hand are kept. Where a looked-up date differs, it shows underneath ("Microsoft Lifecycle: 9 Apr 2024") with Use this date to take it. Your 18 Dec dates are not overwritten.
    - Reporting Services and other year-named products: a decision covering every version of a product no longer puts a new release with different dates on the same entry. A later Reporting Services 2022 becomes its own entry, set up like the 2019 one.
    - Existing entries with no dates fill in at the daily support refresh after the release. No migration is involved.
    - ADR 0198 is amended (§4–7). The list of products is configuration (`lifecycle_known.json`), not code, so adding one is an edit to that file.

    Different from the task as written:
    - Commvault: endoflife.date says 11.42 is supported until 15 Jun 2028. The 15 Jul 2026 you typed is when 11.46 came out. Your date stands, and the catalogue's date shows beside it. If Commvault confirm 11.42 maintenance ended in July, keep yours.
    - Nessus isn't in endoflife.date, so it isn't covered yet. The on-premises data gateway's "last six monthly releases" rule isn't a fixed date, so it isn't covered either.

    Checked: lint, types, the full backend unit suite (6,051 passed, including 21 new tests) and 235 integration tests. The new integration tests cover Commvault Mixed with each server reading its own release, a typed date standing, the daily fill, and Reporting Services 16 becoming its own entry. Frontend typecheck, lint and tests pass. CI went green.
- id: 01MA553CC9SCQX6DHNQ7DTRG65
  author: Steve Vine
  at: 2026-12-18T18:02:19.40081Z
  text: |-
    Pre-UAT on staging (0f011a10d), E2E Test Company, as E2E Admin A: **Passed** for what staging holds. Two parts **Couldn't check** (see the end).

    What I did and saw:
    1. Discovered ▸ Software lists the known products with their dates:
       - Azure Data Studio: 28 Feb 2026, ended. Its window says "Source: Microsoft Lifecycle (retired; replaced by the MSSQL extension for Visual Studio Code)".
       - Microsoft Monitoring Agent: 31 Aug 2024.
       - Visual C++ 2013 runtimes and SQL Server 2012 Native Client: Microsoft's dates, out of support.
       - SQL Server 2019 LocalDB and VS 2017 Isolated Shell: their dates.
       - Edge, WebView2 and the 2015–2022 Visual C++ runtimes: "No published end date (kept up to date by the publisher)". ✓
    2. I added Azure Data Studio to the register as SFT-56. It reads **Out of support · Ended 28 Feb 2026**, with the replacement named in Lifecycle. ✓
    3. I typed 30 Jun 2026 by hand. My date stands, and underneath it shows "Microsoft Lifecycle (…): 28 Feb 2026" with **Use this date**. Clicking it took 28 Feb 2026. ✓
    4. I added Microsoft Edge (SFT-57). It reads **Supported, no end date** · "No published end date (kept up to date by the publisher)", not Not recorded. ✓
    5. mpwxautomate (AST-71) now reads Out of support because of Azure Data Studio: the asset follows its worst software, as designed.

    Couldn't check: staging has no Commvault (Mixed releases) and no second Reporting Services release. Both are covered by the integration tests. Look on production after release:
    - Commvault ContentStore should list 11.42 and 11.46 under "Support by release".
    - Your hand-set dates should show the catalogue's date beside them.

    A small thing, not a defect: in Discovered ▸ Software the "Support ends" column is blank for evergreen apps. Their window and the register entry say "No published end date".

    Test data left in E2E Test Company: SFT-56 Azure Data Studio and SFT-57 Microsoft Edge.

    Screenshots: ~/compass-uat/141/COM-2619/
assignee: steve
label:
- improvement
priority: medium
task_status: review
---
Found by Steve testing Inventory on production (v0.52.0), 2026-12-18.

## What's wrong
Compass fills in support dates only for operating systems, database engines, language runtimes and Kubernetes. Every other entry in the Software register reads **Support: Not recorded** unless someone types the dates in, even when the publisher's dates are fixed and public.

On moneypenny's production register, 155 entries read Not recorded. 21 of them had well-known published dates, and most were already **out of support**. Steve's asset Support was reading better than reality as a result (a technology asset's support is the worst of its software, ADR 0150). On 18 Dec I set them by hand, each with a note saying so:
- SQL Server parts and tools by year: 2016 / 2017 Database Engine Services, 2019 LocalDB, 2012 Native Client (16 servers), 2017 and 2019 Reporting Services
- Visual C++ 2010 / 2012 / 2013 redistributables (2013 on 14 servers), Visual Studio 2013 and Remote Tools for VS 2013 / 2015 / 2017
- Office 2003 Web Components, Lync Server 2013 prerequisites
- Retired tools: Microsoft Monitoring Agent and omsagent (retired 31 Aug 2024, 25 assets), Azure Data Studio (retired 28 Feb 2026, 10 servers)
- Python 2, Node.js 0.x, Windows 10 (one device with no release reported)
- PowerShell 7.6, Entra Connect Sync 2.6.3.0

There are two more gaps:
- **One date per entry can't describe a product supported release by release.** Commvault 11.42 (three servers, ended 15 Jul 2026) and 11.46 (fifteen servers, no end yet) share one entry, so it stays Not recorded. The same goes for the On-premises data gateway (only the last six monthly releases are supported) and Nessus.
- **A whole-product rule files every year's release on one entry.** Reporting Services 2017 and 2019 were on one entry until I split them by hand. A future 2022 install would land on the 2019 entry.

## What people see after the fix
- **Well-known products get their published dates automatically**, the way Windows and SQL Server engines do today. This covers:
  - Microsoft products with a fixed lifecycle, named by year (SQL Server components and tools, Visual Studio and its redistributables, Office, Lync / Skype for Business, Exchange)
  - Products Microsoft has retired, which read **Out of support** from their retirement date, with the replacement named where one is published (Monitoring Agent → Azure Monitor Agent, Azure Data Studio → the MSSQL extension for VS Code)
  - Products supported per release where the release is known (PowerShell, Entra Connect Sync, Commvault, Proxmox VE, Nessus)
- **Where installs of one entry are on different releases with different dates**, the entry says so instead of Not recorded. For example, "Mixed: 11.42 out of support on 3 servers, 11.46 supported". Each server's Support shows the date of the release actually on it.
- **Products with no published end date** (evergreen apps such as Edge, VS Code, Chrome Remote Desktop, and agents that update themselves) read as such, e.g. **"No published end date (kept up to date by the publisher)"**, instead of a blank that looks like nobody checked.
- **Dates set by hand are kept.** Where a looked-up date differs from one typed in, the entry shows both and lets the person choose, so the 18 Dec hand-set dates aren't overwritten unseen.

## Done when
- [ ] On production, SQL Server 2012 Native Client, Visual C++ 2013 and the Monitoring Agent show Out of support with Microsoft's dates without anyone typing them
- [ ] Azure Data Studio shows Out of support from 28 Feb 2026 and names its replacement
- [ ] Commvault ContentStore shows the three 11.42 servers as out of support and the 11.46 servers as supported, not Not recorded
- [ ] A new SQL Server Reporting Services release found later is filed under its own year with its own dates, not on the 2019 entry
- [ ] Edge, VS Code and similar read "No published end date" rather than Not recorded
- [ ] An entry whose dates were set by hand keeps them; a differing looked-up date is shown alongside for the person to accept or ignore

## Notes
- Dates today come from `core/lifecycle_snapshot.json` (endoflife.date data), mapped in `core/lifecycle.py` `_PRODUCTS` (os:*, runtime:*, database engines, k8s, RDS). endoflife.date already carries cycles for powershell, commvault, proxmox-ve, nessus (check), azure-devops-server, visual-studio, office, mssqlserver, exchange, sharepoint and others: extend the snapshot and the map first.
- Microsoft's own lifecycle (learn.microsoft.com/lifecycle) covers products endoflife.date doesn't, such as SQL Server components and tools, Lync, and the retired agents. A small curated list in the snapshot is fine. It must stay **configuration, not per-service code**, the same as the snapshot is now.
- The year/release often lives in the product name ("Visual C++ 2013 Redistributable", "SQL Server 2017 Database Engine Services") rather than the version number. The version (12.x, 14.x) maps to the year for Microsoft products: decide which to trust when they disagree. Office 2003 Web Components reports a 12.x build, which is the 2007-era component.
- Per-install support is the general form of COM-2618 (.NET filed by its first number). Do them together or make this follow 2618.
- The whole-product rule "Every version of Microsoft SQL Server Reporting Services" (filed by Steve's rule on 18 Dec) is what files every release on one entry. Either the rule language gains "by release year", or year-named Microsoft products are filed per year by default.
- Probably **on the chain** if per-install support needs new fields; independent if it's snapshot and mapping only.
