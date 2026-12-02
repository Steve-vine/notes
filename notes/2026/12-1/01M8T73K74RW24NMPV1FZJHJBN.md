---
id: 01M8T73K74RW24NMPV1FZJHJBN
created: 2026-12-02T01:50:02.98096Z
updated: 2026-12-02T01:50:20.121447Z
type: task
title: Security Feed ▸ Products counts only live systems for each product, and a decommissioned asset's installed software can still be removed, as its decommission dialog says
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2363
sprint: s5b5ggc
assignee: steve
label:
- bug
priority: medium
task_status: active
---
**Independent** (screen + read logic, no migration). Found in sprint 136's pre-UAT of COM-2338 on staging (958a8994e), 2 Dec.

## What happens
- COM-2338 made the Security Feed match only software installed on **live** technology assets, and name only live systems. But **Security Feed ▸ Products** still shows PHP "on 2 systems", counting an installation on a decommissioned test asset.
- On a **decommissioned** asset, installed software has no **Remove** button, though the decommission dialog says its links can still be removed.

## What should happen
- Products counts and lists only live systems for each product, the same as the matches. A product installed only on decommissioned assets reads as not installed anywhere live.
- A decommissioned asset's installed software can be removed by whoever manages the Inventory (history kept), as the dialog says. Or, if it shouldn't be removable, the dialog stops saying so: pick whichever matches ADR 0072's decommission rules and say which in the PR.

**Done when:** tests cover the Products count leaving out decommissioned assets, and the Remove behaviour; on staging, PHP's Products row counts live systems only.