---
id: 01M8KBJ1XDH73NSDWXQE0GPX6K
created: 2026-11-29T09:53:10.061633Z
updated: 2026-11-29T13:17:32.684219Z
type: task
title: Staging has a Windows test server Compass can reach by PowerShell remoting, and a Linux test server it can reach by SSH
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2264
sprint: stm49ky
comments:
- id: 01M8KBS091M5TVMX8AZ011A2D1
  author: Steve Vine
  at: 2026-11-29T09:56:57.761509Z
  text: 'Decided (Steve, 29 Nov 2026): the Windows server being added for the Server Agent in sprint 133 is also the Windows test server for scripts, so no separate one. This task only adds what scripts need on it: PowerShell remoting over HTTPS (5986) with a certificate Compass can check, a test account for remoting, a test IIS application pool and a test service. Whatever the Server Agent''s checks rely on is left alone. A script restarting the test pool or service shouldn''t affect what the agent reads, but if it ever does, that will be noted here.'
assignee: steve
label:
- feature
priority: medium
task_status: active
---
**Independent** (test infrastructure only). ADR 0190, Consequences. Needed before the Windows and Linux script tasks can be checked on staging.

## What's needed
- **Windows: the sprint 133 Server Agent test server, used for both** (Steve, 29 Nov 2026). It's reachable from Compass's worker on PowerShell remoting over HTTPS (5986), with a certificate Compass can check (or its CA pasted on the integration). It needs a test account for remoting, and something harmless for scripts to change: an IIS application pool and a test service. Nothing the Server Agent's checks rely on is changed.
- **Linux:** the Server Agent's Ubuntu test server (or a twin) gains an SSH service with a test user that signs in by key, allowed to restart one test service with sudo and no password. It also needs a file scripts can write to.
- Both are approved under Internal addresses on staging, hold nothing real, and are listed in `scripts/e2e/README.md`, with their credentials beside the other test passwords (never in the repo).

**Done when:** from staging's worker, a remoting session to the Windows server and an SSH session to the Linux server each sign in and run a harmless command.