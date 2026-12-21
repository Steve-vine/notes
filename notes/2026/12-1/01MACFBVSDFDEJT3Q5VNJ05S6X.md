---
id: 01MACFBVSDFDEJT3Q5VNJ05S6X
created: 2026-12-21T14:16:24.109364Z
updated: 2026-12-21T19:42:47.979445Z
type: task
title: '[2.4] Owner, criticality, environment and business service come from rules for every asset, endpoints included'
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2665
sprint: shmmcvn
blocked_by:
- 01MACFAAFNQ6W2B3B9PNZ7MK95
comments:
- id: 01MACJWW5ACVGDYQ7GNERPD6FY
  author: Steve Vine
  at: 2026-12-21T15:18:07.274488Z
  text: Track 1 (asset register). Built by the Track 1 builder started 21 Dec.
assignee: steve
label:
- feature
priority: medium
task_status: active
---
**Route stage 2: one asset register.** Needs ADR [0.1].

**Why**
Discovery rules already file cloud resources. Endpoints, and the new image and repository assets, need the same treatment, so nobody fills in 1,000 laptops by hand and Discovered becomes "what no rule covers".

**Done when**
- One set of rules (by source, tag, group, OU, Automox or Intune group, primary user's department, name pattern) sets the owner, criticality, environment, location and business service of any kind of asset.
- A person's edit to one asset wins over the rule and says so.
- Each asset says which rule set each value, and a rule can be previewed before it applies.