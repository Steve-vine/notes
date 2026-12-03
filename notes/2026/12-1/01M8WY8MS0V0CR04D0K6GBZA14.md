---
id: 01M8WY8MS0V0CR04D0K6GBZA14
created: 2026-12-03T03:13:14.52883Z
updated: 2026-12-03T03:13:17.977397Z
type: task
title: A technology asset's "Last seen" fact shows when an agent server joined, not when it last reported
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2391
sprint: s5b5ggc
assignee: steve
label:
- bug
priority: medium
task_status: active
---
**Independent** (screen only). Fix-forward for COM-2375. Found in sprint 136's round-2 pre-UAT pass on staging (89428eb1b), 3 Dec.

## What happens now
- On an agent-reported server, the header's **Last seen** fact shows the date the server joined.
- srv-rig-ubuntu reads "28 Nov 2026", but it checked in and was read at 03:10 on 3 Dec.
- Its Seen by card correctly says "last read 3 Dec 2026".
- mpwxautomate reads 29 Nov, but it last checked in on 30 Nov.
- Screenshot: ~/compass-uat/sprint-136/COM-2372/04-read-arrived-history.png.

## What changes
- Last seen uses the same date the Seen by card uses: for a server known through the agent, when it last reported; for every other source, when that source last saw it. The latest of them wins, as now.

**Done when:** a vitest covers an agent-reported server whose join date is older than its last read; on staging srv-rig-ubuntu's Last seen matches its Seen by card.