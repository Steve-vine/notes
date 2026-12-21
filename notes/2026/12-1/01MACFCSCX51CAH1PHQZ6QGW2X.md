---
id: 01MACFCSCX51CAH1PHQZ6QGW2X
created: 2026-12-21T14:16:54.429064Z
updated: 2026-12-21T14:20:37.685996Z
type: task
title: '[3.4] A coverage view: how much of each kind of asset is checked by a tool, how much is inferred, and what nothing covers'
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2670
sprint: shmmcvn
blocked_by:
- 01MACFD7N6SHRXD7ZV2YZFB6YB
- 01MACFCHYCVF5F8QXGTVZCDT18
assignee: steve
label:
- feature
priority: medium
task_status: todo
---
**Route stage 3: evidence and coverage.** Needs [3.1] and [3.2].

**Done when**
- Vulnerabilities (and the Security Dashboard) show coverage per kind of asset: endpoints, servers, cloud, images, repositories. For example: "Workstations: 72% of findings detected, 28% inferred; 41 devices with no detecting source; 12 stale".
- Each figure opens the list behind it.
- An asset with no detecting source reads **Not assessed** for its apps, never "No vulnerabilities".
- The view shows how coverage has moved over time, so adding or removing a tool shows as the needle moving.
- Polaris can answer "how much of the estate is actually scanned?".