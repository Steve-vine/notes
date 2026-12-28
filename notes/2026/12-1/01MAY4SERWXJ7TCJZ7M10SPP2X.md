---
id: 01MAY4SERWXJ7TCJZ7M10SPP2X
created: 2026-12-28T10:57:54.972978Z
updated: 2026-12-28T10:58:04.502877Z
type: task
title: A VPC's support reads "Doesn't apply" and stays out of support counts
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2760
sprint: s027cqc
assignee: steve
label:
- feature
priority: medium
task_status: todo
---
**Steve, 28 Dec 2026:** "Support isn't applicable to VPC's."

## What's wrong
This morning's asset rule "VPC *" (AWS, resources) made 14 VPC assets on production (AST-517 to AST-530). Each reads support **Not recorded: its own end of support isn't recorded**, which accounts for 14 of the 41 Not recorded systems.

Nothing a person can set clears it. The closest setting, **N/A**, means "no support of its own, so its installed software decides", and N/A with nothing installed reads Not recorded on purpose (ADR 0150, for a VM that hasn't reported its software yet). I tried it on AST-517 and put it back. A VPC never has software, so it stays Not recorded for good.

## Fix
- A technology asset's own support gets a fourth setting, **Doesn't apply**, alongside a date, Unknown and N/A. It means the asset has no support to track at all, whatever is installed on it.
- An asset set to Doesn't apply reads **Support: Doesn't apply**. It isn't counted in any support state: not on Technology Assets' support filter or counts, not on Overview, the Security Dashboard or packs. Its software still shows on its Software tab.
- It can be set on the asset's edit form, through Polaris (`inventory_update_technology_asset`), and by an asset rule, so the rule that makes VPCs can make them Doesn't apply. A person's edit still wins (ADR 0202). Nothing in code knows what a VPC is (ADR 0147 §9).
- Amend ADR 0150 with this one setting. The N/A rule is unchanged.

## Done when
- On staging, an asset set to Doesn't apply reads "Doesn't apply" and drops out of every support count. Setting it back to a date, Unknown or N/A restores the earlier behaviour.
- An asset rule can set it for the assets it makes.
- After release, I set the 14 production VPCs (and the "VPC *" rule) to Doesn't apply, and Not recorded goes from 41 to 27.

On the chain: it adds a value to the asset's support and changes the API.