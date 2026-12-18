---
id: 01MA4W2PQAQ7TABWCKYPQF3SJC
created: 2026-12-18T15:24:40.042894Z
updated: 2026-12-18T17:29:54.234899Z
type: task
title: After a deploy, a job the old worker had lined up isn't lost for an hour, and System status doesn't call the lane stuck meanwhile
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2625
sprint: s7jttha
comments:
- id: 01MA537ZR5XG8QX8NDJPT20T77
  author: Steve Vine
  at: 2026-12-18T17:29:53.157756Z
  text: |-
    Built, merged and on staging: PR #2615 (independent: no migration, no API change), staging eae4fd0ac, Browser smoke 43/43. Staging is now on 0f011a10d (another session's deploy, which includes this).

    What changes:
    - **Who holds each job.** When a worker takes a job off its queue, Compass records which worker took it, and which run of that worker. Only names and times, never what the job is about.
    - **Hand-back.** Every minute, alongside System status's recorder, any job held by a worker that has gone goes back to the front of its queue, and a live worker runs it.
      - "Gone" means not seen for System status's online window (3 minutes), or restarted under the same name. That's the same rule System status already uses for leftover running jobs.
      - The put-back is kombu's own, done in one step, so a job is never queued twice even if the dying worker hands it back at the same moment.
      - A job held by a live worker, including a scheduled retry waiting until it's due, is never touched. So retries still run on time, once.
    - **System status** no longer counts a gone worker's jobs as waiting, so a lane isn't called slow or stuck because of them.

    After a deploy that kills a worker, its lined-up jobs now run about 3 to 4 minutes later instead of an hour later. I didn't lengthen the 30 seconds workers get to stop: once jobs are handed back, it no longer matters.

    Tests, against a real Valkey:
    - A job stranded exactly as a killed worker leaves it goes back on its queue and a real worker then runs it.
    - A real worker records what it takes, and the record is cleared once the job runs.
    - Each rule: a live worker's job left alone; a worker gone only a moment ago given time; gone long enough; restarted in place; no worker online at all.
    - A job that has already started is never put back.
    - Unit suite: 6054 passed.

    On staging:
    - The new workers record every job they take, on the general, access changes, status and backup lanes. The records stay at about four, one per worker, each from the last minute, and are cleared as the jobs start.
    - **Not yet seen live:** the next rollout (another session's, 17:24) stopped the old worker cleanly, so nothing was stranded and nothing needed handing back.
    - One job taken at 16:53:55 by the worker this deploy replaced is still stranded. That worker predated the change, so there's no record of it. It will be redelivered the old way at about 17:54, and until then General may read stuck. This is a one-off for this transition.

    Seeing it live needs a worker killed outright (e.g. forced deletion of the staging worker pod), which I haven't done without Steve's OK.
assignee: steve
label:
- bug
priority: medium
task_status: review
---
Found in my pre-UAT of COM-2615 on staging 15e47d1c6, 18 Dec 2026, 15:23. **Not caused by sprint 142**: it was there before. COM-2615 itself passed.

## What happened
After the 14:53 worker rollout, System status showed General **Stuck**: "4 queued, oldest waiting 29 min 58 s", with 5 workers online and "Nothing is running".
- The queues were empty. All 4 were jobs that workers had taken off the queue but not yet started.
- Three were held by the live worker (taken at 15:20), which is normal.
- The fourth, a heartbeat job, was taken at **14:53:08** by the worker being replaced. That worker had 30 seconds to stop. If it's mid-job when the 30 seconds run out, it's killed outright, and whatever it had lined up isn't handed back.
- The broker redelivers such a job only after its redelivery timeout, an hour by default. So for up to an hour after a deploy:
  - that job (on production, perhaps an access change or a feed read) doesn't run;
  - System status counts it as waiting and calls its lane stuck.

## To decide in the build
- How a job lined up by a worker that has gone gets handed back promptly. Shortening the broker's timeout isn't enough on its own: scheduled retries wait in the same place, so a short timeout would run them early or twice.
- Whether to give workers longer to finish (more than 30 seconds) as well.
- System status: a job lined up by a worker no longer online is shown apart, not counted as waiting. "Waiting" keeps meaning a job no live worker has.

## Done when
- [ ] After a worker rollout, every job the old workers had lined up runs within a few minutes, not an hour.
- [ ] System status doesn't call a lane slow or stuck because of jobs held by a worker that has gone.
- [ ] Scheduled retries still run when they're due, once.