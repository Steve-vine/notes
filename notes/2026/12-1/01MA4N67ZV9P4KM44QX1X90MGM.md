---
id: 01MA4N67ZV9P4KM44QX1X90MGM
created: 2026-12-18T13:24:15.995708Z
updated: 2026-12-18T14:25:31.916437Z
type: task
title: Software support dates are looked up for well-known products beyond operating systems, databases and runtimes (Microsoft's fixed lifecycle, retired tools, per-release products)
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2619
sprint: szastez
assignee: steve
label:
- improvement
priority: medium
task_status: active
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
