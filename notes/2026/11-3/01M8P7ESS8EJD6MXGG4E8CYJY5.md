---
id: 01M8P7ESS8EJD6MXGG4E8CYJY5
created: 2026-11-30T12:39:12.42404Z
updated: 2026-11-30T14:22:29.359707Z
type: task
title: Hide Server ▸ Windows server while Windows remote scripting is parked, so staging can be released
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2306
sprint: stm49ky
comments:
- id: 01M8PCR1GX77JHEAP3Z4CYGYAQ
  author: Steve Vine
  at: 2026-11-30T14:11:38.141267Z
  text: |-
    Built and merged: PR #2316 (main 027956ead), deployed to staging 30 Nov.

    What changed:
    - Add ▸ Server offers SQL Server database and Linux server (SSH) only.
    - A script's "Sends to" never lists a Windows server.
    - Polaris's descriptions of action integrations and script drafting no longer mention Windows servers.
    - The Windows code, its API and its tests stay for COM-2305. No migration, no API change.

    Pre-UAT on staging (027956ead), as E2E Admin B in E2E Test Company: **Passed.**
    - Add ▸ Server: SQL Server database and Linux server (SSH), no Windows server.
    - To prove "Sends to" leaves Windows out, a throwaway Windows integration was added through the API first (the API still allows it). A PowerShell script's "Sends to" listed the Linux test server, the Web/API echo service and the SQL Server database, not the Windows one. A SQL script's "Runs against" was unchanged (the SQL Server database). The throwaway integration was then deleted.
    - Screenshots: ~/compass-uat/134/COM-2306/.

    Deploy note: the deploy's Browser smoke had 41 of 42 screen walks pass and the journeys 13/13. The failure was the viewer's walk (2 of 3) timing out clicking Reports in the Compass menu, which this change doesn't touch; the same happened on the previous deploy (8a4c681cf) and passed when re-run. Re-run dispatched.
- id: 01M8PDBXFFRY9XZ99YJ157C4W4
  author: Steve Vine
  at: 2026-11-30T14:22:29.359542Z
  text: 'Browser smoke re-run on staging 027956ead: green, journeys 13/13 and every screen 42/42.'
assignee: steve
label:
- feature
priority: high
task_status: review
---
**Independent** (screen only; no migration, no API change). Windows remote scripting is parked in COM-2305 (COM-2265 and COM-2266 cancelled). Its code is on main and staging. This hides it from people so everything on staging can go to production as it stands.

## What people see
- **Admin ▸ Integrations ▸ Action ▸ Add ▸ Server** offers SQL Server database and Linux server only. Windows server isn't offered.
- **A script's "Sends to"** never lists a Windows server.
- **Polaris** isn't told it can draft scripts for Windows servers, so it doesn't offer to.
- Nothing else changes. Linux servers, SQL Server and Web/API work as before. Compass's own Windows support stays in the code, out of sight, ready for COM-2305.

**Done when:** on staging, Add ▸ Server shows SQL Server database and Linux server and no Windows server; a script's "Sends to" lists no Windows server; Linux and SQL Server integrations and scripts are unaffected.