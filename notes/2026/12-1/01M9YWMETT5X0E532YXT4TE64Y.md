---
id: 01M9YWMETT5X0E532YXT4TE64Y
created: 2026-12-16T07:38:55.194825Z
updated: 2026-12-16T07:39:06.24556Z
type: task
title: A dropped connection part-way through a Collection read is tried again, not the end of the run
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2577
sprint: sb9n123
assignee: steve
priority: medium
task_status: active
---
**What Steve saw (production, 16 Dec):** the GitHub integration's *Actions secrets* feed failed its 02:24 run with "Compass couldn't reach the service". The other two GitHub feeds on the same account ran fine in the same minute.

**Why:** the run had read 135 repositories' secrets without trouble; the next request lost its connection before GitHub answered (a dropped or reset connection, which happens now and then over a few hundred requests). Compass already tries a request again when the service is slow to answer, but a dropped connection ended the whole run at once. Nothing in the log said what really went wrong. A manual re-run worked.

**Behaviour:**
- A Collection read whose connection drops, resets or can't be opened is tried again after a short pause, the same number of times a slow answer is (four in all), before the run fails.
- When it still fails, the message stays "Compass couldn't reach the service", and the worker's log records what actually happened (the kind of network error and the address), so the next one can be diagnosed.
- Only reads are retried. An action integration's call (one that changes something) is still sent once and never repeated.

**Done when:** a read that loses its connection once and then succeeds completes its run; a read that loses it every time fails with the same message after four tries; the log line names the error. No migration, no API change: independent.