---
id: 01M8P7ESS8EJD6MXGG4E8CYJY5
created: 2026-11-30T12:39:12.42404Z
updated: 2026-11-30T12:39:15.022323Z
type: task
title: Hide Server ▸ Windows server while Windows remote scripting is parked, so staging can be released
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2306
sprint: stm49ky
assignee: steve
label:
- feature
priority: high
task_status: active
---
**Independent** (screen only; no migration, no API change). Windows remote scripting is parked in COM-2305 (COM-2265 and COM-2266 cancelled). Its code is on main and staging. This hides it from people so everything on staging can go to production as it stands.

## What people see
- **Admin ▸ Integrations ▸ Action ▸ Add ▸ Server** offers SQL Server database and Linux server only. Windows server isn't offered.
- **A script's "Sends to"** never lists a Windows server.
- **Polaris** isn't told it can draft scripts for Windows servers, so it doesn't offer to.
- Nothing else changes. Linux servers, SQL Server and Web/API work as before. Compass's own Windows support stays in the code, out of sight, ready for COM-2305.

**Done when:** on staging, Add ▸ Server shows SQL Server database and Linux server and no Windows server; a script's "Sends to" lists no Windows server; Linux and SQL Server integrations and scripts are unaffected.