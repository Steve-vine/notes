---
id: 01MAXZGE3G2JJMPZPFZVW6BV1N
created: 2026-12-28T09:25:36.496694Z
updated: 2026-12-28T09:26:09.933574Z
type: task
title: 'Cisco ISE: support dates for 3.2 and 3.3, leave the 3 appliances off the agent list, decide on MPWXISE02'
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2752
sprint: s027cqc
assignee: steve
label:
- chore
priority: medium
task_status: todo
---
**Background (27 Dec):**
- The three ISE appliances were marked as vendor appliances, and RHEL 7 was replaced:
  - AST-148 now runs ISE 3.2 (SFT-22);
  - AST-92 now runs ISE 3.3, filed as a release line of SFT-22, which is approved.
- Neither release has support dates yet, so both read support not recorded.

**What to do**
1. **Support dates:** on Inventory ▸ Software ▸ SFT-22 (Cisco ISE), enter Cisco's end-of-support dates for 3.2 and 3.3, from Cisco's end-of-life notices.
2. **Agent list:** MPATLISE01, MPWXISE01 and MPWXISE02 show under "without an agent". They're appliances and can't take the agent, so leave them off that list. Claude can do this through Polaris if you prefer.
3. **MPWXISE02:** decide whether it's still needed. If not, decommission it in Compass and remove it from the directory.

**Done when:** ISE 3.2 and 3.3 show real support dates, the ISE appliances no longer show as missing an agent, and MPWXISE02 is either kept on purpose or decommissioned.