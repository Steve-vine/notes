---
id: 01MAY8XBY4HYXSH886CYRPT0JG
created: 2026-12-28T12:09:57.44459Z
updated: 2026-12-28T14:51:53.167676Z
type: task
title: Nightly figures are filed under the day they were due, don't wait behind long jobs, and 26 Dec is filled in
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2763
sprint: s027cqc
comments:
- id: 01MAYJ5M2W5NTSK8A146TT3B9N
  author: Steve Vine
  at: 2026-12-28T14:51:45.116442Z
  text: |-
    Pre-UAT: Partly checked; the main part needs tonight's run. Staging (staging-20261228-1417), E2E Test Company, 28 Dec ~14:45 UTC. Screenshots: ~/compass-uat/s027cqc/COM-2763/.

    What I checked
    - Vulnerabilities ▸ Overview "Open over time" draws for 30 and 90 days with no gaps.
    - There are daily figures from 30 Oct to 27 Dec: 59 days, none missing, all observed.
    - Staging had no 26 Dec gap, so nothing was reconstructed (rebuilt_days 0).

    To look at tomorrow
    - On staging: the 28 Dec figure is filed under 28 Dec even if the run is late, and the run logs the day it filed.
    - The nightly figures run in their own lane (the worker-figures container).
    - On production, after release: 26 Dec appears marked reconstructed, and no kept day moved.
assignee: steve
label:
- bug
priority: medium
task_status: review
---
**Steve, 28 Dec 2026:** "Why are there no vulnerability values for 26th December? The open over time graph has a gap there." Then: "Yes, log it and add it to the queue."

## What's wrong
The nightly figures are taken by Beat at 23:30 (posture), 23:40 (vulnerabilities) and 23:45 (Security Dashboard), UTC (`core/celery_app.py`). Each stamps `datetime.now(UTC).date()` at the moment it runs (e.g. `tasks/vulnerabilities.py` `take_vulnerability_snapshots`).

On production on 26 Dec, `security_feed.raise_exact_matches` ran for 2,491 s (about 23:15–23:56) on the worker, and `run_control_checks` backed up behind it. The figures ran late (Datadog, kube_namespace:compass-prod):

| Figure | Due | Ran | Filed under |
|---|---|---|---|
| Posture | 23:30 | 23:59:20 | 26 Dec |
| Vulnerabilities | 23:40 | 00:00:37 | **27 Dec** |
| Security Dashboard | 23:45 | 00:01:53 | **27 Dec** |

The 27 Dec 23:40 run then replaced the early "27 Dec" figure, so 26 Dec has no vulnerability or Security Dashboard figure, and the Overview's open-over-time graph and the Security Dashboard's trend show a gap. This will recur any night a long job runs past midnight.

## Fix
1. **A figure is filed under the day it was due.** A late run (after midnight, or hours late) stamps the day its Beat entry fired for, not when it ran. This applies to all the nightly figure tasks (posture, vulnerabilities, Security Dashboard, Inventory's missing patches, and any other nightly "what it said at the end of the day" figure). An early-morning run never overwrites the next day's figure.
2. **The nightly figures don't wait behind long jobs.** They run in a lane of their own (a queue the long Security Feed, collection and matching jobs don't use), so a 40-minute job can't hold them up. Say in the PR how the worker(s) consume it, and add the Helm values if a worker needs the queue added. Production values change only through the chart, which Steve updates.
3. **Fill 26 Dec once.** Use the same reconstruction the history rebuild uses (`rebuild_vulnerability_history`: from each finding's first-seen and fixed dates), marked as reconstructed as those days already are. Only for a day with no figure, never over a kept one. Do the same for the Security Dashboard's 26 Dec if its figures can be reconstructed; if not, say so and leave the gap shown as a gap.
4. Each nightly task logs which day it filed, so a late run is visible in the logs.

## Done when
- A test runs each nightly figure task "late" (after midnight UTC) and it files under the day it was due. Running it twice for the same day keeps one figure.
- The nightly figure tasks are routed to their own queue, and a long-running task on the default queue doesn't delay them (test or routing check).
- After release, production's open-over-time graph has a 26 Dec point, marked reconstructed, and nothing moved on any kept day.

Independent unless it needs a migration (a "reconstructed" flag already exists for rebuilt days). Built in the queue after COM-2762.