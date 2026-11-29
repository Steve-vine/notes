---
id: 01M8K6PEBCWYCH451F78G0KJ8M
created: 2026-11-29T08:28:10.988142Z
updated: 2026-11-29T21:15:16.083781Z
type: task
title: 'SQL Server and Exchange are matched exactly: each server''s build against Microsoft''s fix for its own update line (GDR or CU for SQL Server, its CU for Exchange)'
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2249
sprint: srsrrbg
comments:
- id: 01M8M4RRERRQ19X31FC39E0P8V
  author: Steve Vine
  at: 2026-11-29T17:13:44.152608Z
  text: |-
    Built: PR #2282, merged to main (goes to staging with the sprint's deploy).

    What people now see
    - A Windows server running SQL Server or Exchange lists the security fixes their builds lack on its Patch level card, next to its Windows ones: "CVE-2026-21522 · High · SQL Server 2019 (CU line) 15.0.4375.4 → 15.0.4385.2 · KB5046860". They count towards Behind like Windows fixes (14 days, 7 if exploited).
    - Each is judged on its own line only: a SQL Server on the GDR line against the GDR fix, one on the CU line against the CU fix; an update that only fixes the other line doesn't concern it. Exchange is judged against the security update for its own cumulative update; a later CU already has it.
    - The feed item says "Affects us: exact match" naming each server's line and build, or that a server has the fix. Version match vulnerabilities are raised and closed for these fixes, one per CVE per server.
    - An Exchange CU Microsoft no longer fixes reads "Exchange Server 2019 CU12 gets no security updates: can't tell exactly; it's out of support" on the Patch level card, on the feed item and in Polaris's "who is exposed". A server whose SQL Server is listed but whose build wasn't read says "build not known" and stays on the possible route.
    - The agent now asks each Windows server two more things: each SQL Server instance's own build, and Exchange's setup program's version.

    Differences from the task
    - The programs list isn't used for SQL Server's build: Windows keeps the version each component was first installed at, so it would read a patched server as unpatched. So only the agent's new reading counts. Cloud SQL Server VMs therefore read "build not known" and stay on the possible route (the cloud lists come from the same programs list).
    - "Out of support" is shown as that note (card, feed item, Polaris); it doesn't change the server's support status in Inventory, because Exchange doesn't appear in the software list at all (Windows files it as an update).
    - Exchange is found where its setup says it's installed; a management-tools-only install would be judged too (Microsoft's updates apply to those as well).

    What Steve should look at
    - No real SQL Server or Exchange server reports to staging, so CI is the proof; the two new agent questions haven't been tried on a real server. When the Windows test server reports: if SQL Server is installed, its Patch level card should list SQL Server fixes with its line and build (or none missing), and its facts should show the instance's build. An Exchange server would be worth one look too, if one can be pointed at staging.
- id: 01M8MJK0QK8Z2TJGFTCGFQBQJA
  author: Steve Vine
  at: 2026-11-29T21:15:16.083548Z
  text: |-
    **Couldn't check** (pre-UAT, 29 Nov, as E2E Admin A in E2E Test Company)

    What I did and saw:
    - Pressed Read now on the server agent so every server answered this build's questions (including the two new ones about SQL Server and Exchange). All three answered by 20:54.
    - mpwxautomate's (AST-71) Patch level card still reads correctly: **Up to date**, "Build 17763.9487 · last update installed 14 Nov 2026 · 44 updates installed", "Security fixes: none missing", and the full list of installed updates.
    - It now also says: "**SQL Server 2019: build not known, can't tell exactly.**" Polaris (through the staging connector, as your account) says the same under "can't tell exactly".
    - Why: the server's software list includes "SQL Server 2019" at 15.0.4153.1, alongside SQL Server Management Studio 18.12.1, its Analysis and Reporting Services parts, the SQL Server 2012 Native Client and the OLE DB Driver 19. The new question about each SQL Server instance's own build brought nothing back.

    What Steve should look at:
    - Does mpwxautomate have a SQL Server **database engine** installed (a SQL Server service), or only Management Studio and its tools?
      - Only the tools: then the "build not known" line is the honest answer, though it might be better not to judge a server with no instance at all. Say if you want that as a task.
      - A real instance: then the new question didn't find it, and that's a defect to log.
    - No Exchange server reports to staging, so the Exchange side can't be tried. CI is the proof for the GDR/CU lines and Exchange.

    Screenshot: ~/compass-uat/133/COM-2249/ast71-patch-level.png
assignee: steve
label:
- feature
priority: high
task_status: review
---
**On the chain** (expected: matching data and the patch level read). Follows ADR 0188 §3. Deferred from COM-2213.

## Why
SQL Server and Exchange still take the "possibly affects us" route, for a person to confirm. Microsoft ships their fixes on parallel lines whose builds can't be compared across lines:
- **SQL Server:** a GDR line (security fixes only) and a CU line (cumulative updates), each with its own fixed build.
- **Exchange:** one security update per supported cumulative update (CU).

Comparing a server's build with the wrong line would say "not affected" wrongly. So Compass needs to know which line each server is on, then compare with that line's fix only.

## What people see
- **Missing fixes:** a Windows server running SQL Server or Exchange lists the security fixes its build lacks on its Patch level card, next to its Windows ones, e.g. "CVE-2026-21522 · High · SQL Server 2019 (CU line) 15.0.4375.4 → 15.0.4385.2 · KB5046860".
- **Vulnerabilities:** Version match vulnerabilities are raised and closed for those fixes, like Windows ones (ADR 0188 §6).
- **Feed item:** reads "Affects us: exact match", with each server's line and build, or "has the fix: not affected, exact match".
- **Line not covered:** an Exchange server on a CU Microsoft no longer fixes reads "Exchange 2019 CU12 gets no security updates: can't tell exactly; it's out of support", and is flagged as out of support.
- **Build not known:** a server whose SQL Server or Exchange build can't be read stays on the possible route, saying why.

## Notes (technical)
- **Microsoft data:** the Microsoft reader's product names already carry the line ("… (GDR)", "… (CU 28)", "Exchange Server 2019 Cumulative Update 14"). Keep the line on each fixed build.
- **The server's line:**
  - SQL Server: from its build range within the release (GDR builds and CU builds don't overlap).
  - Exchange: from its build's third part (15.2.1544 = CU14).
- **Reading the build through the agent:**
  - SQL Server: the instance's PatchLevel registry value.
  - Exchange: ExSetup.exe's file version. osquery's `file` table gives product_version on Windows.
  - Add the questions if the programs list isn't exact enough. Confirm both on the real Windows test server Steve is adding to staging.
- **Cloud SQL Server VMs:** take the same route when discovery reports the full build.

**Done when:** in CI, a GDR-line build lacking a GDR fix is missing it, while a CU-line server isn't judged by the GDR fix (and the reverse); an Exchange CU14 build below its security update is missing it; an out-of-support CU reads "can't tell". On staging, once Steve's Windows test server reports: its SQL Server (if installed) is judged exactly.