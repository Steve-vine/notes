---
id: 01MAY4SERWXJ7TCJZ7M10SPP2X
created: 2026-12-28T10:57:54.972978Z
updated: 2026-12-28T19:46:18.621048Z
type: task
title: 'Asset rules can make a "Cloud resource": something in a cloud that isn''t a machine, whose support doesn''t apply'
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2760
sprint: s027cqc
comments:
- id: 01MAYJ5BMGFED3W01ESZJ9E8B9
  author: Steve Vine
  at: 2026-12-28T14:51:36.46419Z
  text: |-
    Pre-UAT: Passed — staging (staging-20261228-1417), E2E Test Company, 28 Dec ~14:45 UTC. Screenshots: ~/compass-uat/s027cqc/COM-2760/.

    - The Technology assets Kind filter offers Cloud resource. The edit form's Kind offers System, Application, Datastore and Cloud resource.
    - AST-77 changed to Cloud resource on the edit form:
      - support reads "Doesn't apply: support is about machines and software", and the list's Support column says Doesn't apply;
      - it kept its 3 open findings and its owner;
      - it left the Not recorded filter, and the support-unknown count went from 39 to 38.
    - Changed back through Polaris (to System): every field returned exactly, and the count went back to 39.
    - Asset rules (Vulnerabilities ▸ Settings ▸ Add an asset rule): "Each becomes" offers Cloud resource.
      - A test rule, "uat-2760-vpc-*", saved and was listed as Cloud resource.
      - Polaris describes it as "become cloud resources".
      - Nothing in E2E fits it. Removed.

    Minor, not blocking:
    - While AST-77 was a Cloud resource, its own page showed no Support section, rather than the "Doesn't apply" wording. It may be the same as images and cloud accounts; worth a look.
    - The asset rules panel's intro still names only images, repositories and cloud accounts.
- id: 01MAZ30ZBXGKG9TWQ39V7GZAFW
  author: Steve Vine
  at: 2026-12-28T19:46:18.620881Z
  text: |-
    Production follow-up, 28 Dec ~19:45 (v0.68.0)
    - AST-517 to AST-530 (the 14 VPCs) changed to Cloud resource through Polaris. Each reads "Doesn't apply: support is about machines and software" and kept its owner and its 4–7 open findings.
    - Not recorded systems: 41 → 27. Inventory figures show cloud_resource 14.
    - The asset rule "cloud resources matching VPC * become systems" still names System, and Polaris has no tool to edit or remove a saved asset rule. A new VPC arriving later would become a system. Steve can change it on screen (Vulnerabilities ▸ Settings ▸ Asset rules: remove it and add "VPC *", AWS, cloud resources, Each becomes Cloud resource), or I can once there's a way.
assignee: steve
label:
- feature
priority: medium
task_status: review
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