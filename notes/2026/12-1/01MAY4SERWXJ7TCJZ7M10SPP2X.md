---
id: 01MAY4SERWXJ7TCJZ7M10SPP2X
created: 2026-12-28T10:57:54.972978Z
updated: 2026-12-28T11:17:16.142574Z
type: task
title: 'Asset rules can make a "Cloud resource": something in a cloud that isn''t a machine, whose support doesn''t apply'
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2760
sprint: s027cqc
assignee: steve
label:
- feature
priority: medium
task_status: todo
---
**Steve, 28 Dec 2026:** "Support isn't applicable to VPC's." Then: "Update COM-2760 as a Cloud resource."

## What's wrong
An asset rule can make four kinds of asset: container image, code repository, cloud account, or system. For the first three, support reads **Doesn't apply: support is about machines and software** (COM-2697), and they stay out of every support count.

This morning's rule "VPC *" (AWS, resources) had to make its 14 VPCs (AST-517 to AST-530) **systems**, since a VPC is none of the other three. A system is expected to have support, so each reads **Not recorded**. Nothing a person can set clears it: N/A with nothing installed reads Not recorded on purpose (ADR 0150). They make up 14 of production's 41 Not recorded systems.

The same would happen to any later rule for the AWS and Azure resources still waiting on Unmatched (845 targets): load balancers, security groups, storage buckets and so on.

## Fix
- A new kind of technology asset, **Cloud resource**: something in a cloud that isn't a machine (a VPC, load balancer, bucket, security group…). It joins image, repository and cloud account as a kind that scanning makes (ADR 0202's kinds), and its support reads **Doesn't apply**, the same way.
- An asset rule can make cloud resources. Its preview and the rule list say so ("… become cloud resources").
- Technology Assets lists them under their own kind, with a Kind filter value. Polaris's `kind` filter takes `cloud_resource`, and the asset-rule tools can make them.
- A person can change an existing asset's kind to or from Cloud resource on its edit form and through Polaris (`inventory_update_technology_asset`), so the 14 VPCs can move without re-making them. They keep their findings, owner and history.
- Nothing in code knows what a VPC is (ADR 0147 §9): the rule says which targets become cloud resources.
- No change to ADR 0150. If ADR 0202 needs a line for the new kind, add it as an amendment.

## Done when
- On staging, a rule previewed and saved to make cloud resources makes assets of kind Cloud resource. Their support reads "Doesn't apply: support is about machines and software", and they aren't counted in any support state.
- An existing system changed to Cloud resource keeps its findings and reads Doesn't apply. Changing it back reads as a system again.
- After release, on production, I change the "VPC *" rule to make cloud resources and move AST-517 to AST-530. Not recorded systems go from 41 to 27.

On the chain: it adds a kind and changes the API.