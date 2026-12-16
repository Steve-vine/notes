---
id: 01M9YWMETT5X0E532YXT4TE64Y
created: 2026-12-16T07:38:55.194825Z
updated: 2026-12-16T13:52:44.017479Z
type: task
title: A dropped connection part-way through a Collection read is tried again, not the end of the run
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2577
sprint: sb9n123
comments:
- id: 01M9YWV31NRAD41N7XB94PSC88
  author: Steve Vine
  at: 2026-12-16T07:42:32.501115Z
  text: 'PR #2567 (feature/com-2577-retry-dropped-connection), auto-merge on. Backend only: core/collection/client.py retries ReadError/WriteError/CloseError/RemoteProtocolError on reads with the existing back-off, logs host + error class on every retry and failure; ConnectError still fails at once. 4 new tests in test_collection_reach.py; 704 collection/feed unit tests pass locally, ruff + mypy clean. Production: the feed was re-run by hand at 07:37 and applied (57 items, 1 gone), so it is Live again. Can''t be shown in the browser: a dropped connection can''t be staged, so pre-UAT will be "Couldn''t check" beyond the tests.'
- id: 01M9YZAKSFRMHFSQQXAZ9RZQ77
  author: Steve Vine
  at: 2026-12-16T08:25:58.319253Z
  text: 'On staging 16 Dec 08:10 GMT: c8b2e8c6c (main = this fix only on top of afa60011d), CI run 49749397787. Smoke check passed; Browser smoke green, 13 + 43 passed (finished 08:24). Pre-UAT: Couldn''t check. A dropped connection can''t be made to happen on staging, so the behaviour is covered by the four tests in test_collection_reach.py. Steve: after release, the GitHub feeds'' nightly runs (02:24) should keep going through the odd dropped connection. If one does fail, the worker log now names the network error. Not released.'
assignee: steve
label: null
priority: medium
task_status: review
---
**What Steve saw (production, 16 Dec):** the GitHub integration's *Actions secrets* feed failed its 02:24 run with "Compass couldn't reach the service". The other two GitHub feeds on the same account ran fine in the same minute.

**Why:** the run had read 135 repositories' secrets without trouble; the next request lost its connection before GitHub answered (a dropped or reset connection, which happens now and then over a few hundred requests). Compass already tries a request again when the service is slow to answer, but a dropped connection ended the whole run at once. Nothing in the log said what really went wrong. A manual re-run at 07:37 worked (57 secrets read, 1 gone).

**Behaviour:**
- A Collection read whose connection drops part-way (reset, closed, cut short) is tried again after a short pause, up to four tries in all, the same as a slow answer, before the run fails.
- A service that can't be connected to at all still fails straight away, so the Test button says it's unreachable without making you wait.
- When it fails, the message stays "Compass couldn't reach the service", and the worker's log records what actually happened (the service's address and the kind of network error), so the next one can be diagnosed.
- Only reads are retried. An action integration's call (one that changes something) is still sent once and never repeated.

**Done when:** a read that loses its connection once and then succeeds completes its run; a read that loses it every time fails with the same message after four tries; the log line names the error. No migration, no API change: independent.