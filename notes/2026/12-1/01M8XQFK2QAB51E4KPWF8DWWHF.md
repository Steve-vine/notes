---
id: 01M8XQFK2QAB51E4KPWF8DWWHF
created: 2026-12-03T10:33:56.567443Z
updated: 2026-12-03T10:34:00.859994Z
type: task
title: An Ubuntu 24.04 server's patch level names the security fixes it's missing, rather than "its release isn't covered by the distribution data" and judging by the last update alone
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2398
sprint: s5b5ggc
assignee: steve
label:
- bug
priority: medium
task_status: backlog
---
**Independent; may be configuration only.** Found 3 Dec on production with the first Linux server, datadogmonitor (AST-176, Ubuntu 24.04.5 LTS "Noble Numbat").

## What happens now
- Its patch level reads **"judged by last update: its release isn't covered by the distribution data"**, and its security fixes are "not covered".
- So CHB-24 (security fixes within the company's days) passes only because something was installed today. Compass can't say which Ubuntu security fixes (USNs) are missing, as it does for Windows servers.
- Compass judges a Linux server exactly only when the Security Feed's **Linux distributions** source holds fixes for its release. Production holds none for Ubuntu 24.04.

## What Steve wants
- Find out why production has no Ubuntu 24.04 fixes. Is the Linux distributions source switched on in production, and does it read Ubuntu? Does it skip 24.04 (noble) or name it differently from how the server's release is matched? Do the same check for 22.04 and 20.04, and for Debian 12.
- Whatever the cause, an Ubuntu 24.04 server's patch level then **names the missing security fixes** (package, fixed version, USN), with known-exploited ones flagged. CHB-24 judges by them, as it does for Windows and the Red Hat family.
- If a release really has no data, say which source would supply it, rather than only "isn't covered".
- If the fix is turning a source on or changing its settings in production, say so on the task. Steve does that on screen, and no code is needed.

## Done when
- datadogmonitor's patch level, after its next read, lists the security fixes it lacks (or "none missing") from Ubuntu's own data, and CHB-24 is judged by them.
- The same works on a staging Ubuntu 24.04 server.
- A test covers matching a 24.04 server to its release's fixes.