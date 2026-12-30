---
id: 01MB34R7VZRGQ59YB270BV1ABZ
created: 2026-12-30T09:33:27.295464Z
updated: 2026-12-30T17:32:21.427227Z
type: task
title: Server agent uploads are taken in a moment and processed in the background, so they never hold up Compass
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2766
sprint: s027cqc
comments:
- id: 01MB38HWKP01TYVDB3882FHSGF
  author: Steve Vine
  at: 2026-12-30T10:39:53.46263Z
  text: |-
    Production incident, 30 Dec (UTC):
    - 08:57: a raise_exact_matches run started on the general worker and never finished.
    - From 09:07: agent uploads held API connections for 5–30 min each.
    - ~09:16–10:26: people got 504s, 42+ in total, including /api/v1/auth/me.
    - By 09:33 the worker stopped taking new jobs.

    Steve:
    - moved the agents' URL, so agents are currently NOT reporting;
    - restarted the API (~10:28): 504s stopped;
    - restarted the worker (~10:36): the queued routine jobs drained at once and the worker is back to normal.

    Suspected interaction: a long raise_exact_matches transaction contending with inventory.apply. COM-2765's builder was asked to commit matching in short batches and report the longest transaction.

    After this ships: put the agents' URL back and check that uploads stay under a few seconds.
- id: 01MB3A4NGMTGWZN6CA5XTP2Q5B
  author: Steve Vine
  at: 2026-12-30T11:07:37.364271Z
  text: |-
    Pre-UAT on staging a22e017f5, 30 Dec 11:07 UK: **Passed**

    - **Deploy:** staging deploy green, smoke green, Browser smoke 44/44.
    - **New consumer:** the worker pod runs seven containers (worker, worker-execution, worker-status, worker-interactive, worker-figures, worker-agent, twingate). worker-agent has a 1Gi limit and is up.
    - **Steps (E2E Test Company):** asked srv-rig-ubuntu for a read now at 11:03:29.
      - At its next check-in, 11:06:36, the upload was answered 200 at once.
      - The worker-agent consumer processed it in 0.29 s ("A server's answers were read into Inventory", trials 0, checks 0, inventory true).
    - **What the server shows:** last read 11:06:36; its patch level (91 missing fixes, 7 critical) and all 22 configuration checks show as expected.
    - **Check-ins:** srv-rig-rocky and srv-rig-ubuntu kept checking in (distributed/read 200) throughout.
    - **Connection holds:** none on /api/agent/* in the API log.

    **After release (production):** put the agents' URL back, then confirm in Datadog that /api/agent/* has no long connection holds and there are no 504s.
assignee: steve
label: null
priority: high
task_status: review
---
## Why

On 30 Dec from about 09:07, production Compass stopped responding for people. Pages waited, then failed with gateway timeouts (42 by 09:26, including the sign-in check).

Cause: each server agent upload (osquery's distributed write) is processed inside the request. It holds an API process and a database connection the whole time. The agent's "any queries?" request (distributed read) waits behind uploads from the same server. Production runs two API processes, so agent traffic starves everyone else.

Uploads got slow on 26 Dec, when production moved to v0.60/v0.61 (the new software model, ADRs 0202/0203). Requests holding a connection for a long time:

| Days | Per day | Average | Longest |
|---|---|---|---|
| 20–25 Dec | ~50–90 | ~12 s | 30 s, with odd spikes to 4 min |
| 26–30 Dec | 370–740 | 200–300 s | 30–60 min |

## What changes for people

- Compass answers normally while servers report. An upload is taken in under a second and its answers reach Inventory shortly after, in the background.
- A server's inventory, patch level and checks read the same as before, just processed off the request.
- Trying a custom check on a server (ADR 0191) still shows its results. They may take a few seconds longer to arrive.

## Done when

- distributed/write accepts and returns in well under a second, whatever the payload. The work runs as a background job, one server at a time (a server's uploads processed in order; a newer one never overwritten by an older one).
- distributed/read never waits behind a server's upload.
- What made processing slow since 26 Dec is found and fixed or bounded, with before/after timings at production's size (~170 servers on the agent, each with its installed software).
- Same results in Inventory as before (tests compare).
- After release: no "held a database connection for a long time" warnings on /api/agent/* paths beyond a few seconds, and no gateway timeouts for people while agents report.

## Scope (implementation)

- `api/agent/router.py` distributed_write currently calls, in the request: custom_trials.apply, custom_runs.apply and inventory.apply. Move them to a Celery task. It takes IDs not objects; JSON only; idempotent. Store the payload (or pass it in the message if sizes allow; measure). Add a TASK_LABELS entry. Pick a queue that doesn't starve the feed lane or the interactive lane.
- `_node` (nodes.seen + rate limit) stays in the request. Make sure distributed_read doesn't lock rows a running upload holds.
- Profile inventory.apply (and what it calls since the 0202/0203 changes) at production scale. Find the per-upload cost that grew on 26 Dec: per-server software layer and catalogue rules, matching triggers, and so on.
- Don't change software matching itself (security_feed version_match / advisory_match / inferred / baseline / company_matches): COM-2765 is batching those in parallel.
- On the chain only if a migration (e.g. a table for queued payloads) or an API change turns out to be needed. Say so.