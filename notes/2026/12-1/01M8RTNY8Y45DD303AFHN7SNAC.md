---
id: 01M8RTNY8Y45DD303AFHN7SNAC
created: 2026-12-01T12:53:38.206577Z
updated: 2026-12-01T12:53:44.959783Z
type: task
title: Inventory's Discovered tab counts software awaiting a decision as well as resources, "Discovered (0/54)", and the Resources / Software switch shows each count
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2336
sprint: s5b5ggc
assignee: steve
label:
- bug
priority: medium
task_status: backlog
---
**Independent** (screen only: both views already know how many are awaiting a decision). Steve, 1 Dec, testing production.

## What's there now
Inventory ▸ **Discovered** has two views, **Resources** (what the connections found) and **Software** (software found on technology assets). The tab's count only counts resources awaiting a decision. mpwxautomate has 54 pieces of software awaiting a decision and no resources, so the tab reads **0** and the 54 are easy to miss.

## What people see
- The tab counts both, resources first and software second, in Steve's format: **Discovered (0/54)**. Hovering the count says "0 resources and 54 pieces of software awaiting a decision".
- When both are 0, no count shows, as for any tab with nothing waiting.
- The **Resources / Software** switch on the tab shows each view's own count ("Resources 0", "Software 54"), so the two numbers in the tab's count are easy to match up.
- Both counts change as decisions are made, without a reload, like the resources count today.
- Opening the tab with nothing in Resources but software waiting goes straight to the Software view.

**Done when:** on staging, as E2E Admin A in E2E Test Company, the Discovered tab's count shows resources/software awaiting a decision and the hover names both; the switch shows each count; deciding one piece of software lowers the second number; with both at 0 there's no count; and the Browser smoke crawl still walks both views.