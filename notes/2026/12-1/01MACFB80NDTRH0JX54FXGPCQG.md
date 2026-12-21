---
id: 01MACFB80NDTRH0JX54FXGPCQG
created: 2026-12-21T14:16:03.861724Z
updated: 2026-12-21T15:34:17.342829Z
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
- id: 01MACKTBQ7A1C8JMBWR5YFTXDY
  author: Steve Vine
  at: 2026-12-21T15:34:13.478823Z
  text: |-
    Track 2 builder, 21 Dec. No code: this is production data, and I don't change production, so the corrections below are for you to make on Security Feed ▸ Products (Moneypenny). On each one, pick the right product or choose Not tracked. I read production to check what each entry is linked to today:

    Checked:
    - SFT-16 Windows Server 2003 R2 (FAXCON) is linked to Microsoft · Windows 10 1507, so 180 advisories land on it, 176 of them known exploited. Change it to Microsoft · Windows Server 2003 if the product list has it, otherwise Not tracked. It's already Not approved.
    - SFT-221 Microsoft Azure PowerShell - June 2015 (0.9.3 on MPTestDB) is linked to Microsoft · Powershell, so PowerShell 6/7 and .NET Core advisories land on it. Change it to Not tracked: it's retired and already marked to remove. VUL-47753 on MPTestDB still names it with Remote Tools for VS 2017, so check that one after the change.
    - SFT-120 Microsoft Office 2003 Web Components 12 (MPWXSQLCLU01) is linked to Microsoft · Outlook (Office 2016/2019 advisories). Change it to Not tracked: it's out of support.
    - SFT-66 Microsoft Visual Studio 2010 Tools for Office Runtime 10 (MPWXAUTOMATE, MPWXSCRIPT and 2 devices) is linked to Microsoft · Outlook. Change it to Not tracked.
    - SFT-220 Microsoft Office 365 Hybrid Configuration Wizard is linked to Microsoft · Office 365. It's on no live system, so nothing is judged today, but change it to Not tracked so it doesn't come back.
    - SFT-61 Microsoft SQL Server 2012 Native Client 11 (16 servers, 36 devices) is linked to Microsoft · SQL Server: 262 engine advisories, 261 of them waiting for someone to decide. Change it to Not tracked: it's out of support, and the engine's advisories don't apply to the client.

    Same pattern, still to check on the Products page (each should show Microsoft · SQL Server today). Give each the driver's own product if the list has one (ODBC Driver for SQL Server, OLE DB Driver for SQL Server), otherwise Not tracked:
    - SFT-241 and SFT-242: ODBC Driver 11 and 13
    - SFT-56 and SFT-57: ODBC Driver 17 and 18
    - SFT-58 and SFT-59: OLE DB Driver 19 and 18
    - SFT-60: Command Line Utilities 15
    - SFT-219: Kerberos Configuration Manager for SQL Server
    - SFT-186: Microsoft SQL Server Extension
    - SFT-73: SQL Server Management Studio 18

    Afterwards, each entry's Advisories tab should show no Not patched count from the old link. The new product map (COM-2672) stops this from happening again: a title is mapped to its own product once, and the shared map ships these drivers as separate products.
assignee: steve
label:
- chore
priority: medium
task_status: review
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