---
id: 01MAENPNDH7MX2BVFZ63Z4GP7K
created: 2026-12-22T10:45:38.353129Z
updated: 2026-12-22T13:31:58.519958Z
type: task
title: 'Vulnerabilities coverage: the Servers links ("servers with no detecting source", "stale") open an empty Technology assets list'
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2686
sprint: shmmcvn
comments:
- id: 01MAES7YF8RJX8MN32KBECK3QT
  author: Steve Vine
  at: 2026-12-22T11:47:30.408026Z
  text: |-
    Merged: PR #2676 (f6ec00ef0). No migration.

    What changed: the Coverage card's Servers links ("no detecting source" and "stale") now open Technology assets with the environment filter on All environments, rather than asking for an environment the list doesn't recognise. They show the servers the card counted. The Workstations links are unchanged.

    Not on staging yet; the coordinating session redeploys.
- id: 01MAEZ77NQ3WGMZXN1WWFF8AS5
  author: Steve Vine
  at: 2026-12-22T13:31:58.519812Z
  text: |-
    Pre-UAT recheck, 22 Dec (staging 83a6c5677), E2E Test Company as E2E Admin A: Passed.

    Steps and what I saw:
    - Vulnerabilities ▸ Overview, Coverage card, Servers line: "28 servers with no detecting source · 6 stale".
    - Clicked "28 servers with no detecting source": Inventory ▸ Technology assets opens with Environment on All (Production 25, Non-production 3), Kind System, Sources No detecting source. It reads "28 technology assets match", 1–28 of 28, with the rows listed.
    - "6 stale" opens the same list on Stale source: "6 technology assets match", 1–6 of 6.
    - The Workstations links still work: "9 devices with no detecting source" opens Devices with 9 of 36, "4 stale" with 4 of 36.

    Screenshots: ~/compass-uat/sprint-144/COM-2686/
assignee: steve
label:
- bug
priority: medium
task_status: review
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