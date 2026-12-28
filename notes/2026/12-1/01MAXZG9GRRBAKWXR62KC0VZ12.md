---
id: 01MAXZG9GRRBAKWXR62KC0VZ12
created: 2026-12-28T09:25:31.800168Z
updated: 2026-12-28T09:26:02.204354Z
type: task
title: Patch the 11 servers that are behind their fix-by targets
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2749
sprint: s027cqc
assignee: steve
label:
- chore
priority: high
task_status: todo
---
**Why:** the server agent marks these servers **Behind**: their last Windows update is older than the fix-by targets allow (Critical 7, High 14 days; otherwise an update expected every 35 days).

**The servers** (production, 28 Dec; last update in brackets)
- MPWXDataWH (23 Nov)
- mpwxhvhost6 (23 Nov)
- mpwxsqlvm2 (27 Nov)
- mpwxhvhost3 (6 Dec)
- mpwxhvhost4 (6 Dec)
- mpwxsqlvm1 (6 Dec)
- mpwxsqlclu01 (6 Dec; Windows Server 2016)
- MPWXDWHTEST (10 Dec)
- MPWXFinApps (10 Dec)
- MPWXHVHOST8 (10 Dec)
- mpwxexchange (12 Dec; Windows Server 2025)

**What to do:** install the outstanding Windows updates. Inventory ▸ a server ▸ Patching lists exactly what each one is missing, known-exploited first.

**Done when:** none of the 11 reads Behind on the server agent page after its next daily read.