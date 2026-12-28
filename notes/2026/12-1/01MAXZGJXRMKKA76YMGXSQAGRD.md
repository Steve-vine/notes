---
id: 01MAXZGJXRMKKA76YMGXSQAGRD
created: 2026-12-28T09:25:41.432141Z
updated: 2026-12-28T09:26:28.900317Z
type: task
title: Decide whether to switch on inferred findings, after the Intune clean-up
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2754
sprint: s027cqc
blocked_by:
- 01MAXZG6S4FXS7BHP42HAW51Z3
assignee: steve
label:
- chore
priority: medium
task_status: todo
---
**Why:** inferred findings are off on production. Switching them on lets Compass raise vulnerabilities for software no scanner covers.

The preview on 27 Dec (v0.65.0) would have raised:
- 360,495 Confirmed and 800 known exploited across 1,329 machines;
- 96,903 Possible (these don't count).

Most of the Confirmed figure is stale laptops:
- Chrome: 234,878 on 60 machines;
- Edge: 88,641;
- macOS: 22,443.

Claude's recommendation: keep them off until the Intune clean-up.

**Wait for:** COM-2747 (the Intune and Entra clean-up).

**What to do:** ask Claude for a fresh preview, read the figures, then switch inferred findings on (Vulnerabilities ▸ Settings) or keep them off.

**Done when:** you've decided and recorded the decision either way.