---
id: 01M8KBJ1XDH73NSDWXQE0GPX6K
created: 2026-11-29T09:53:10.061633Z
updated: 2026-11-29T09:53:40.062099Z
type: task
title: Staging has a Windows test server Compass can reach by PowerShell remoting, and a Linux test server it can reach by SSH
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2264
sprint: stm49ky
assignee: steve
label:
- feature
priority: medium
task_status: todo
---
**Independent** (test infrastructure only). ADR 0190, Consequences. Needed before the Windows and Linux script tasks can be checked on staging.

## What's needed
- **Windows:** a test server reachable from Compass's worker on PowerShell remoting over HTTPS (5986), with a certificate Compass can check (or its CA pasted on the integration). It needs a test account and something harmless for scripts to change: an IIS application pool and a test service. It can be the Windows server being added for the Server Agent (sprint 133), if Steve is happy for it to serve both, or a separate one.
- **Linux:** the Server Agent's Ubuntu test server (or a twin) gains an SSH service with a test user that signs in by key, allowed to restart one test service with sudo and no password. It also needs a file scripts can write to.
- Both are approved under Internal addresses on staging, hold nothing real, and are listed in `scripts/e2e/README.md`, with their credentials beside the other test passwords (never in the repo).

**Done when:** from staging's worker, a remoting session to the Windows server and an SSH session to the Linux server each sign in and run a harmless command.

**For Steve:** whether the sprint 133 Windows server can also be the remoting test server.