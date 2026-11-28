---
id: 01M8HMVPCAYJ0MMJD8XD1Y0GBF
created: 2026-11-28T17:57:14.25053Z
updated: 2026-11-28T18:34:29.419842Z
type: task
title: 'A PowerShell or Python script can reach the network in its first second or two, before the seal takes hold: the runner waits until it''s sealed, and won''t run the script if it isn''t'
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2239
sprint: s09wwd3
comments:
- id: 01M8HPZW31KE588BFV9678KFQK
  author: Steve Vine
  at: 2026-11-28T18:34:28.321593Z
  text: 'Done in PR #2247 (merged). Before a PowerShell or Python script runs, the runner now checks that it can reach nothing: it tries the cluster''s own address and an internet address, every quarter of a second. The script runs only once neither connects. If either still connects after 20 seconds, the script never runs, and the run fails with "The script runner couldn''t confirm it was sealed off, so the script didn''t run" (an Alert; it can be retried). The local runner used for development is unchanged. Tested: with an address that answers, the script doesn''t run and the reason is given; with none, it runs as before. I''ll re-run the staging probe after the redeploy and report it here.'
assignee: steve
label:
- bug
priority: high
task_status: review
---
**Defect from the sprint 132 pre-UAT pass (COM-2230).** Independent: **no migration, no API change.**

## What was seen
On staging, a Python probe script tried to reach Compass, the cluster and the internet the moment it started. It **reached all three**: the cluster's API address on 443, 1.1.1.1 on 443, and the cluster's DNS server by IP. The same probe run after a **10-second wait was refused everywhere**. Name lookups failed both times, as designed.

So the deny-all network rule is right, but the cluster applies it to a new script pod a moment after the pod starts. A script that acts at once runs unsealed. It holds no credential, so it can't sign in to anything. But it could send its inputs somewhere, or probe the network.

## What changes
- Before running the script, the runner checks that it can't reach anything, and waits (briefly) until it can't.
- If it still isn't sealed after a short limit, the run **fails without running the script**: "The script runner couldn't confirm it was sealed off, so the script didn't run." That's an Alert in the Event log, and the run can be retried.
- Nothing else changes: same pod, same rules.

**Done when:** on staging, the probe script run straight away is refused everywhere (Compass, the cluster, the internet), as it is after a wait; a normal script still runs in a few seconds.

Screenshots and the probe's output: `~/compass-uat/132/COM-2230/`.