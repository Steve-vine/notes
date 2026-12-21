---
id: 01MACFBVSDFDEJT3Q5VNJ05S6X
created: 2026-12-21T14:16:24.109364Z
updated: 2026-12-21T21:00:25.85281Z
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
- id: 01MAD6FNBW4Y23MDZ2CNEQERFN
  author: Steve Vine
  at: 2026-12-21T21:00:25.852547Z
  text: |-
    Merged (#2661). Inventory ▸ Discovered ▸ Rules has a new section, Value rules. Each rule matches assets by source, kind, tag, fact, name pattern or the primary user's department, and sets any of: owner, criticality, environment, location, business service. Rules work for every asset, devices included, and are checked in order, so the first rule that sets a field wins.

    - Saving a rule shows first which assets it changes, from what to what.
    - Rules run after each discovery run and each devices read. A new device vulnerability goes to the owner a rule gave the device.
    - Each asset has a "Values and who set them" card, on a technology asset's Seen by tab and in a device's window. Each value says whether a rule set it (naming the rule) or a person did.
    - A value a person sets is never overwritten by a rule. Hand back returns it to the rules. On a device, a person can also set a value by hand.
    - Every change made by a rule is in the activity log.

    Choices I made:
    - There's no "primary user's manager" owner yet.
    - A business service a rule names is added to the asset's services, not swapped for the others.
    - Group and OU membership are matched as facts.
    - Rules can be added and deleted, not reordered or edited.
    - Polaris has no tool for these rules yet, because the Inventory area is at its 128-tool limit.

    Not on staging yet; that waits for the testing session's deploy.
assignee: steve
label:
- feature
priority: medium
task_status: review
---
**Route stage 2: one asset register.** Needs ADR [0.1].

**Why**
Discovery rules already file cloud resources. Endpoints, and the new image and repository assets, need the same treatment, so nobody fills in 1,000 laptops by hand and Discovered becomes "what no rule covers".

**Done when**
- One set of rules (by source, tag, group, OU, Automox or Intune group, primary user's department, name pattern) sets the owner, criticality, environment, location and business service of any kind of asset.
- A person's edit to one asset wins over the rule and says so.
- Each asset says which rule set each value, and a rule can be previewed before it applies.