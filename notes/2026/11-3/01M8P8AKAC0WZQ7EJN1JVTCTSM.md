---
id: 01M8P8AKAC0WZQ7EJN1JVTCTSM
created: 2026-11-30T12:54:23.308865Z
updated: 2026-11-30T15:57:35.052629Z
type: task
title: SQL Server LocalDB, client drivers and Management Studio aren't mistaken for a SQL Server database server; the drivers are judged against Microsoft's fixes for them by their own version
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2308
sprint: srsrrbg
comments:
- id: 01M8P8N21FHQSYSAX29W5PWE3B
  author: Steve Vine
  at: 2026-11-30T13:00:06.06363Z
  text: |-
    More from the software list review (30 Nov):
    - **LocalDB** appears in mpwxautomate's list as **"SQL Server" 2019, database engine** (version 15.0.4153.1). That's the root of the "build not known" line. After this task it should read "SQL Server 2019 LocalDB", not as the engine.
    - **Management Studio** appears four times: "Microsoft SQL Server Management Studio - 18.12.1", "SQL Server Management Studio", and two "… for Analysis Services / Reporting Services" components. Each carries **15.0.18424.0**, its internal build, while the product version people and Microsoft's fixes use is **18.12.1**, which is only in the name.
      - Judging SSMS needs the 18.12.1 version, taken from the name where the installer's version is the internal build.
      - It's one product: the component rows should fold into the one entry.
    - **Microsoft Analysis Services OLE DB Provider** (15.0.2000.832) and **Integration Services** (15.0.2000.229) are client and tool components too, not the engine.
- id: 01M8PC8XDX6JE7Z2P0BMMTNETD
  author: Steve Vine
  at: 2026-11-30T14:03:22.429777Z
  text: |-
    Built: PR #2318, merged to main (goes to staging with the sprint's deploy).

    What people see:
    - LocalDB is no longer taken for a SQL Server database server. It shows in a server's software list as its own entry, "SQL Server 2019 LocalDB", not "SQL Server 2019, database engine". Integration Services, Analysis Services (and its OLE DB Provider), Reporting Services, Native Client, the OLE DB and ODBC drivers and Management Studio never count as the database server either.
    - Only a server with a real database instance gets a SQL Server line on its Patch level. When the agent has asked a server for its SQL Server instances and it has none, there's no SQL Server line, whatever its software list says. So mpwxautomate's "SQL Server 2019: build not known" goes at its next read. A server the agent has never asked (a cloud server, for example) still says "build not known" as before. A real instance is still judged by its own build, as in COM-2249.
    - Management Studio is one entry. Its four rows fold into "SQL Server Management Studio" at 18.12.1, the version in its name, not the installer's internal 15.0.18424.0.
    - The OLE DB and ODBC drivers, Management Studio, LocalDB and Native Client are judged by their own version against the fixes Microsoft names them in, matched on the same major version: Driver 19 by Driver 19's fixes, Management Studio 18 by 18's. Each missing fix shows on the server's Patch level, the Security Feed judges each server at its own version, and Version match raises the vulnerability and closes it once the next read shows the fix. A fix for the Linux or Mac driver doesn't count against a Windows server. Anything Microsoft names in no fix (LocalDB today) stays "possibly affects us", as other software does.

    What differed and why:
    - Staging's Security Feed (I only read it) has no Microsoft fix naming the OLE DB or ODBC drivers, or Management Studio 18. The only one is for "SQL Server Management Studio 22". So on staging, mpwxautomate's OLE DB driver and Management Studio are recognised and checked by version, but no fix applies to them yet, and nothing is missing. That's the "or say why not" case. The rule is proven in CI against Microsoft-shaped fixes, including an older OLE DB Driver 19 that's missing a fix and a newer one that has it.

    What Steve should check on staging, after mpwxautomate's next read:
    - Its Patch level no longer says "SQL Server 2019: build not known".
    - Its software list shows "SQL Server 2019 LocalDB" and a single "SQL Server Management Studio" at 18.12.1.
- id: 01M8PJT1ECTHBCR8HH1AMFBZT5
  author: Steve Vine
  at: 2026-11-30T15:57:35.052256Z
  text: |-
    **Pre-UAT: Passed**, with one small follow-up noted (staging 10369550b, 30 Nov ~15:55)

    **Steps:**
    - After the deploy and a fresh read, opened mpwxautomate's Server agent details and software list.
    - Opened the company's Missing fixes list (E2E Test Company).

    **Seen:**
    - **Patch level:** no SQL Server line at all; "SQL Server 2019: build not known" has gone. Security fixes are judged, and none is missing.
    - **Software list:**
      - "SQL Server 2019 LocalDB" 15.0.4153.1 is its own entry and isn't the database server.
      - "SQL Server Management Studio" reads 18.12.1.
      - "Microsoft OLE DB Driver 19 for SQL Server" is 19.3.5.0, and "Microsoft SQL Server 2012 Native Client" is 11.4.7462.6.
    - **Missing fixes:** mpwxautomate isn't on the list. Staging's Security Feed has no Microsoft fix naming these drivers or SSMS 18, so nothing applies yet; the version rule is proven by the automated tests only.

    **Small follow-up, not a failure:** two Management Studio helper entries still show on their own: "SSMS Post Install Tasks" 15.0.18424.0 and "Visual Studio 2017 Isolated Shell for SSMS". They don't affect matching. Say if you'd like them folded into Management Studio too.
assignee: steve
label:
- bug
priority: medium
task_status: review
---
**Independent** (matching rules; no migration or API change expected). Follows COM-2249, whose pre-UAT couldn't be checked. Found 30 Nov.

## What's wrong
mpwxautomate's Patch level reads **"SQL Server 2019: build not known, can't tell exactly"**. Steve checked: the server has no SQL Server database engine, only:
- Microsoft OLE DB Driver 19 for SQL Server
- Microsoft SQL Server 2012 Native Client
- Microsoft SQL Server 2019 LocalDB
- Microsoft SQL Server Management Studio 18.12.1

Compass took the LocalDB entry ("Microsoft SQL Server 2019 LocalDB", version 15.0.4153.1) as a SQL Server 2019 installation. It then looked for the engine's build, found no instance, and said it couldn't tell. LocalDB is a developer copy of the engine that runs on demand, not a database server; the others are client drivers and tools.

## What people see after the fix
- **No engine, no SQL Server line:** a server with no SQL Server database engine has no SQL Server line on its Patch level. LocalDB, Native Client, the OLE DB and ODBC drivers, and Management Studio never count as "SQL Server 2019 installed".
- **The drivers are judged by their own version.** Microsoft's security updates name them as products in their own right ("Microsoft OLE DB Driver 19 for SQL Server", "Microsoft ODBC Driver 18 for SQL Server", "SQL Server Management Studio") with fixed versions, and several OLE DB driver CVEs in 2023–2026 were remote code execution. Where Microsoft names the product and a fixed version, the server's installed version is compared exactly, like Windows builds:
  - its missing fixes show on the Patch level ("Microsoft OLE DB Driver 19 for SQL Server 19.3.0002 → 19.3.0003 · KB…");
  - Version match vulnerabilities are raised and closed.
- **LocalDB** is judged by its own version against the fix Microsoft publishes for LocalDB, where it publishes one. Where it doesn't, it stays on the possible route like other software.
- **A real database engine** keeps COM-2249's exact judging by its instance build.

## Notes (technical)
- Where SQL Server products are recognised from the programs list (`core/security_feed/` SQL/Exchange matching, COM-2249): only a server with an engine instance (the instance's registry PatchLevel answer) gets the engine line. Program names containing LocalDB, Native Client, OLE DB Driver, ODBC Driver or Management Studio map to their own products, by name, not to the engine release.
- The drivers' and SSMS's installed versions come from the programs list, which is exact for those MSIs. Match them against Microsoft fix entries whose product name names that driver, the same way the Windows line matching reads fix entries in the database.
- Check real Microsoft product names in the feed on staging (read-only) before writing the name rules.

**Done when:**
- In CI:
  - a server with only LocalDB, Native Client, the OLE DB driver and SSMS has no SQL Server engine line;
  - an older OLE DB Driver 19 version is missing Microsoft's fix and a fixed one isn't;
  - a real engine instance is still judged by its build.
- On staging, mpwxautomate no longer says "SQL Server 2019: build not known". Its OLE DB driver and SSMS are judged by version, or say why not.