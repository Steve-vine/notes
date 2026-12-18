---
id: 01MA4W2PQAQ7TABWCKYPQF3SJC
created: 2026-12-18T15:24:40.042894Z
updated: 2026-12-18T16:26:05.814099Z
type: task
title: After a deploy, a job the old worker had lined up isn't lost for an hour, and System status doesn't call the lane stuck meanwhile
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2625
sprint: s7jttha
assignee: steve
label:
- bug
priority: medium
task_status: active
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