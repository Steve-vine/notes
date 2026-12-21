---
id: 01MACFB80NDTRH0JX54FXGPCQG
created: 2026-12-21T14:16:03.861724Z
updated: 2026-12-21T15:18:13.477375Z
type: task
title: '[1.4] Correct the Security Feed product links we know are wrong (SQL drivers, Office components, Windows Server 2003, Azure PowerShell)'
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2661
sprint: shmmcvn
comments:
- id: 01MACJX2755T6RCAV3V65HP0YC
  author: Steve Vine
  at: 2026-12-21T15:18:13.477202Z
  text: Track 2 (software and matching). Built by the Track 2 builder started 21 Dec.
assignee: steve
label:
- chore
priority: medium
task_status: todo
---
**Route stage 1: quick win.** Production data only, no code.

**Why**
The 21 Dec review of 30 days of advisories found Software entries linked to the wrong product. Every advisory for that product then lands on them:
- Windows Server 2003 R2 linked to Windows 10 1507.
- Azure PowerShell 0.9.3 linked to PowerShell 7.x.
- Office 2003 Web Components, and Visual Studio 2010 Tools runtime, linked to Outlook / Office 16.x.
- About 10 SQL Server drivers and tools (Native Client, ODBC, OLE DB, Management Objects…) linked to the SQL Server engine.
- Office 365 linked through the Hybrid Configuration Wizard.

**Done when**
- Each wrong link is removed, or corrected to the right product, on production, with Steve's go-ahead and listed in a comment.
- The Advisories on those entries are checked afterwards, and the "Not patched" counts that came from the wrong link are gone.