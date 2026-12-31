---
id: 01MB5G4FRXC89J60VTS1WWGA1B
created: 2026-12-31T07:30:51.805107Z
updated: 2026-12-31T08:50:41.841946Z
type: task
title: A large Azure subscription's vulnerability read finishes without the worker running out of memory
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2773
sprint: st5307n
assignee: steve
label:
- bug
priority: high
task_status: active
---
## Why

Found on production, 31 Dec, during the COM-2768 watch. The main worker (2 GiB) still runs out of memory. The vulnerability read of one large Azure subscription (starting 59994d3c) was cut off at about 07:53, 13:45 and 19:38 on 30 Dec and 01:17 on 31 Dec, each time with a worker restart. It last finished at 01:48 on 30 Dec, so its vulnerabilities in Compass are out of date, and each restart cuts off whatever else is running.

## What changes for people

That subscription's vulnerabilities are up to date again, and feeds and directory reads stop being cut off.

## Likely cause (from the code and logs, not yet measured)

`read_subscription` in `core/vulnerabilities/clouds/azure.py` builds the whole subscription's findings in memory before `record` saves them. A Collection feed was running beside it at the 19:38 and 01:17 kills. COM-1396 fixed the same kind of problem for AWS.

## Done when

- The memory of this read is measured on production-size data, before and after, and which step uses it is known.
- The read's memory stays bounded however large the subscription is.
- What it raises, updates and closes is unchanged, and a read that stops part-way still closes nothing.
- The 00:37 kill on 31 Dec is explained, or logged separately. It wasn't this read: an AWS vulnerability read and a control checks run were queued or running.
- On production, the read finishes, and COM-2768's 48 hours start again.