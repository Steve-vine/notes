---
id: 01MAENPNDH7MX2BVFZ63Z4GP7K
created: 2026-12-22T10:45:38.353129Z
updated: 2026-12-22T11:25:33.674544Z
type: task
title: 'Vulnerabilities coverage: the Servers links ("servers with no detecting source", "stale") open an empty Technology assets list'
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2686
sprint: shmmcvn
assignee: steve
label:
- bug
priority: medium
task_status: active
---
Found in the pre-UAT pass on 22 Dec (staging d8ad002dc), E2E Test Company, while checking COM-2670.

**What happens**
On Vulnerabilities ▸ Overview, the Coverage card's Servers line reads "36 servers with no detecting source · 6 stale". Clicking either number opens Inventory ▸ Technology assets showing "No technology assets yet. Add the systems, applications and datastores people access." and "0 of 0". The list never loads.

**Why** (technical)
The link asks for every environment as `environment=all`, which the Technology assets list doesn't accept (it takes production or non-production only), so the list request is refused (422).

**Done when**
- Both Servers links open Technology assets showing the servers the card counted, across every environment.
- The Workstations links keep working as now.

Screenshot: ~/compass-uat/sprint-144/COM-2670/04-servers-link-empty-list.png