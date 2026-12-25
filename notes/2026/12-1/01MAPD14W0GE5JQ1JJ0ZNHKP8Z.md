---
id: 01MAPD14W0GE5JQ1JJ0ZNHKP8Z
created: 2026-12-25T10:48:00.128692Z
updated: 2026-12-25T10:48:03.973183Z
type: task
title: Polaris can change or clear the Security Feed product a Software entry is linked to
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2724
sprint: shmmcvn
assignee: steve
priority: high
task_status: active
---
Found 25 Dec in production setup step 7. Steve decided that 10 of Moneypenny's Software entries should move as the products their titles name, not the product an old Security Feed link says. The drivers and tools are:
- Microsoft ODBC Driver 17 and 18, the OLE DB Driver 18 and 19, the Command Line Utilities 15 and the SQL Server 2012 Native Client, all linked to SQL Server
- Microsoft SQL Server Extension and Kerberos Configuration Manager for SQL Server, linked to SQL Server
- Edge WebView2 Runtime, linked to Edge
- Azure PowerShell, linked to PowerShell

Only the Security Feed ▸ Products screen can change or undo that link. Polaris has no tool for it, so the move keeps refusing: "its Security Feed link says microsoft/sql-server, its titles microsoft/odbc-driver-for-sql-server".

**Done when:**
- Polaris can, for one or several Software entries in a company:
  - show the Security Feed product each is linked to (confirmed, suggested or not tracked)
  - link it to another product
  - mark it not tracked
  - undo the link so it goes back to Compass's suggestion
- Same rights as the screen. It asks first and previews what changes, and the activity log records it as the person via Polaris.
- Tested against real Postgres.