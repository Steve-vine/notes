---
id: 01MAXZG6S4FXS7BHP42HAW51Z3
created: 2026-12-28T09:25:28.996766Z
updated: 2026-12-28T09:25:51.499624Z
type: task
title: Remove stale laptops, desktops and Macs in Intune and Entra
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2747
sprint: s027cqc
assignee: steve
label:
- chore
priority: high
task_status: todo
---
**Why:** Compass counts every machine Intune and Entra still list. Many Moneypenny laptops and Macs haven't been seen for months but are still listed, so they carry old software and inflate the figures. The 27 Dec inferred-findings preview would have raised 234,878 Chrome findings on just 60 laptops, nearly all of them long unseen or marked InStock or Defective in Intune. Steve decided (27 Dec) not to add a "don't count machines unseen for 60 days" rule in Compass: stale devices are removed at the source.

**What to do**
- In Intune: retire or delete devices that are no longer in use (unseen for a long time, InStock, Defective or lost).
- In Entra: delete the matching device objects, including the Entra-only Macs (14 on macOS 13–15, nearly all stale).

**Done when**
- The next Intune and Entra reads in Compass show the smaller fleet: Inventory ▸ Devices counts drop, and the stale laptops are gone.
- Tell Claude, who then runs a fresh inferred-findings preview for COM-2754.