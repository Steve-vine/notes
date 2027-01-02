---
id: 01MB5G4FRXC89J60VTS1WWGA1B
created: 2026-12-31T07:30:51.805107Z
updated: 2027-01-02T11:38:26.781153Z
type: task
title: A large Azure subscription's vulnerability read finishes without the worker running out of memory
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2773
sprint: st5307n
comments:
- id: 01MB5PDJM12BQS8P91AP9XT5QC
  author: Steve Vine
  at: 2026-12-31T09:20:41.089773Z
  text: |-
    Measured, and the "Likely cause" above was wrong: the read already works page by page, and gathering and saving 4,000 findings peaks at about 30 MB.

    The largest step found was after the save, when descriptions and scores are filled in from the Security Feed. It loaded each named CVE's whole record from every source. At the size of production's largest batch (1,304 CVEs, 18 MB of records) the process grew by 128 MB; it now grows by 13 MB, with identical results for all 500 vulnerabilities compared. The same step runs for AWS and every feed.

    Also changed: a scheduled feed lets the service's raw answers go before it saves. How much that frees hasn't been measured.

    Still open:
    - These don't account for all the growth seen on production (about 400 to 700 MB). The hourly shared mailbox read's separate process (about 365 MB) is a likely contributor, but not proven.
    - What a read gathers still grows with the size of the subscription, at under 10 MB per 1,000 findings, so it is small but not strictly bounded.
    - The 00:37 restart isn't explained and is logged as its own task.
    - The proof is production: the 59994d3c read finishing, and COM-2768's 48 hours starting again after this is released.

    PR #2753.
- id: 01MB5TYQWN6Z7BBR90X28K68GX
  author: Steve Vine
  at: 2026-12-31T10:39:57.845527Z
  text: |-
    **Pre-UAT: Passed on staging** (staging-20261231-1019, 31 Dec). Whether it cures production can only be seen there.

    - "Issues in clouds" ran on the new code at 10:24: 33,953 findings, applied in 109 seconds (108 to 158 seconds in the four runs before).
    - The main worker peaked at 905 MB of its 1,536 MB limit from its start to 10:40, that feed included. No restarts.
    - Browser check green: 13 journeys, 44 screens.

    Not checked: the feed that ran out of memory on production, at production's size. After a release, watch the main worker's memory and restarts for 48 hours (COM-2768). COM-2775 covers the restart this task doesn't explain.
- id: 01MB62685ENF972XMK7WV4QB34
  author: Steve Vine
  at: 2026-12-31T12:46:23.918359Z
  text: |-
    **On production, 0.72.0 (31 Dec): first run clean, not yet proven.**

    - The large Azure subscription (59994d3c) was read in 122 seconds: 8,650 findings, no errors.
    - The AWS vulnerability read finished in 281 seconds.
    - The worker was at about 680 to 735 MB in samples during the Azure read, and its peak since starting stayed at 1,287 MB of 2,048 MB. That peak came before 12:23; which job caused it isn't known. No restarts.

    The same Azure read also finished at 07:44 on 0.71.0, so one success doesn't prove the fix. COM-2768's 48 hours do.
- id: 01MBB338JXQ5PF3E3GC10AJZCE
  author: Steve Vine
  at: 2027-01-02T11:38:26.780897Z
  text: |-
    **Held on production for 48 hours** (31 Dec 11:26 to 2 Jan 11:26 GMT).

    - The large Azure subscription (59994d3c) was read 8 times, every six hours, and every read finished. Each handled about 8,650 findings, and saving took 65 to 90 seconds.
    - All 8 AWS vulnerability reads finished too.
    - The main worker had no restarts and no out-of-memory kills. Its highest use was 1,870 of 2,048 MiB, at about 14:10 on 31 Dec, when no Azure read was running.

    Full figures are on COM-2768.
assignee: steve
label:
- bug
priority: high
task_status: done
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