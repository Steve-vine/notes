---
id: 01M8WY8MS0V0CR04D0K6GBZA14
created: 2026-12-03T03:13:14.52883Z
updated: 2026-12-03T03:28:46.126786Z
type: task
title: A technology asset's "Last seen" fact shows when an agent server joined, not when it last reported
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2391
sprint: s5b5ggc
comments:
- id: 01M8WZ504DYCBY7B5HGW04SA1Y
  author: Steve Vine
  at: 2026-12-03T03:28:43.661511Z
  text: |-
    Merged: PR #2401 (3a4e632f6), 3 Dec 03:25. Screen only, no migration, no API change.

    What people now see: on a technology asset known through the server agent, the header's Last seen fact shows when the server last reported (the same date as its Seen by card's "last read"), not the day it joined. For every other source it is that source's last sighting; the latest of them wins, as before.

    Tests: a new vitest (a server that joined 28 Nov and was read 3 Dec shows 3 Dec); the asset page (54) and the Seen by card's related tests pass; tsc, eslint, prettier clean.

    Still to check: on staging once the next deploy carries it, srv-rig-ubuntu's Last seen should match its Seen by card. I'll add the pre-UAT result here.
assignee: steve
label:
- bug
priority: medium
task_status: review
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