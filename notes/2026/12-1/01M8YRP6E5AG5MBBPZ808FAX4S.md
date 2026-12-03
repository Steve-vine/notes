---
id: 01M8YRP6E5AG5MBBPZ808FAX4S
created: 2026-12-03T20:14:16.005559Z
updated: 2026-12-03T20:14:24.453922Z
type: task
title: Security Feed items tied on known exploited, severity and CVSS are ordered by EPSS (likeliest first), so the Security Dashboard's "Most urgent this week" and Polaris's "what's new" always list them in the same order
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2429
sprint: sy55wsa
assignee: steve
label:
- bug
priority: low
task_status: active
---
**Independent** (no migration, no API change). Fix-forward from the COM-2414 pre-UAT pass on staging, 3 Dec.

## What's wrong
In E2E Test Company the dashboard's "Most urgent this week" listed CVE-2026-21510 then CVE-2026-21513. Polaris's "what's new" listed them the other way round. Both are known exploited, High, CVSS 8.8. The shared order (known exploited → severity → CVSS) has no tie-breaker, so each keeps the order its own query returned. COM-2414's "Done when" asks for the dashboard's three to be the ones Polaris lists first.

## What people should see
Where two items tie on known exploited, severity and score, the one more likely to be exploited (EPSS) comes first, then the newer, everywhere the shared order is used: the dashboard and Polaris's "what's new". Here 21510 (EPSS 61%) comes before 21513 (16%).

## Notes (technical)
- `core/security_feed/urgency.urgency()` takes the EPSS score and adds `-epss` (missing counts as 0), then the item key for a stable last resort.
- Callers: the dashboard's `urgent_items` and Polaris's `item_urgency(row)` (`assistant/tools/security_feed.py`).
- Unit test: two tied items come out EPSS-first in both.

**Done when:** on staging, E2E Test Company's "Most urgent this week" and Polaris's "what's new" (7 days) list the same three items in the same order. Browser smoke green.