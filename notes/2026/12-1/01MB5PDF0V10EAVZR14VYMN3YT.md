---
id: 01MB5PDF0V10EAVZR14VYMN3YT
created: 2026-12-31T09:20:37.403073Z
updated: 2026-12-31T09:20:47.960352Z
type: task
title: Find what ran the main worker out of memory at 00:37 on 31 December
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2775
sprint: st5307n
assignee: steve
label:
- bug
priority: medium
task_status: todo
---
## Why

Split from COM-2773, which asked for this restart to be explained or logged separately. It is not explained.

## What the logs show

- 00:37:34: a full Microsoft directory sync finished (63 s; 1,572 people, 3,486 groups, 70,894 memberships).
- 00:37:35: a scheduled reports job finished. Nothing more is logged until the worker starts again at 00:38:07.
- Received and still waiting or just started: the AWS vulnerability read (561dc360), a control checks run, an AD sync and an AWS secrets read. All ran again after the restart.
- The logs don't say when a job starts, so which job was running isn't known.

## Known so far

- The AWS read is the largest vulnerability source: about 131,600 findings stored, 21,300 of them open.
- The hourly shared mailbox read starts a separate PowerShell process of about 365 MB in the same container. The worker's own memory limit doesn't count it.

## Done when

- The job that used the memory is known from a measurement, not a guess, and fixed or shown not to need it.
- If it doesn't happen again in COM-2768's 48 hours on the release with COM-2773, close this as not repeated, and say so.