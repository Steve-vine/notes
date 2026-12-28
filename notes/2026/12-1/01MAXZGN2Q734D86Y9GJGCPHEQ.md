---
id: 01MAXZGN2Q734D86Y9GJGCPHEQ
created: 2026-12-28T09:25:43.639484Z
updated: 2026-12-28T09:26:19.756953Z
type: task
title: File the 64 resources waiting in Discovered (web apps, function apps, CSP SoftCat)
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2755
sprint: s027cqc
assignee: steve
label:
- chore
priority: low
task_status: todo
---
**Why:** 64 cloud resources wait in Inventory ▸ Discovered ▸ Resources (28 Dec): 35 web apps, 19 function apps and the CSP SoftCat subscription's resources. They aren't in Inventory yet, so they have no owner, no business service and no findings filed against them.

**What to do:** decide how each group should be filed: added to an existing system, made into assets of their own, or discarded. Claude can draft discovery rules through Polaris and preview each one. You approve each rule before it's saved.

**Done when:** nothing is waiting in Discovered ▸ Resources, or what's left is there on purpose.