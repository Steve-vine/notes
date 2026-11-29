---
id: 01M8MJFN42HG0MH5Y07CH0ZG3X
created: 2026-11-29T21:13:25.890304Z
updated: 2026-11-29T21:45:20.203961Z
type: task
title: 'A custom check''s Misconfiguration vulnerability names the check, not just what came back ("srv-rig-ubuntu: Nothing came back")'
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2296
sprint: srsrrbg
assignee: steve
label:
- bug
priority: medium
task_status: active
---
**Independent** (the vulnerability's wording). Fix forward for COM-2254. Found in the pre-UAT pass on 29 Nov.

## What went wrong
A custom server check (CHC-28 "the cron service is running", switched on for E2E Test Company and scoped to srv-rig-ubuntu) failed on that server because nothing came back. It raised **VUL-89 "srv-rig-ubuntu: Nothing came back"** (Low, Misconfiguration, source Server agent).

Built-in checks title theirs with what was seen ("mpwxautomate: TLS 1.0 and TLS 1.1 are on…"), which reads well because the built-in wording says what's wrong. A custom check's "what was seen" is just its answer ("Nothing came back", or "active_state: failed, id: cron.service"), so the register shows a vulnerability nobody can understand from its title. The check's name is only in the description.

## After the fix
- A custom check's vulnerability is titled with the server and the check's name, e.g. "srv-rig-ubuntu: fails CHC-28 · the cron service is running", and keeps what was seen in its details as now.
- Built-in checks' titles stay as they are.
- An open one already raised takes the new title at its next read (or stays; say which).

**Done when:** in CI, a failing custom check raises a vulnerability whose title names the server and the check, and a built-in check's title is unchanged. On staging, srv-rig-ubuntu's vulnerability for CHC-28 names the check.

Screenshot: ~/compass-uat/133/COM-2254/ (vul89).