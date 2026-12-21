---
id: 01MACFBQHJC28K6XDWA90AA42W
created: 2026-12-21T14:16:19.762852Z
updated: 2026-12-21T20:12:33.696779Z
type: task
title: '[2.3] Container images, code repositories and cloud accounts become assets by rule, so findings on them stop waiting on Unmatched'
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2664
sprint: shmmcvn
blocked_by:
- 01MACFAAFNQ6W2B3B9PNZ7MK95
comments:
- id: 01MACJWNYBV47Y29XF0HVJTTW0
  author: Steve Vine
  at: 2026-12-21T15:18:00.906972Z
  text: Track 1 (asset register). Built by the Track 1 builder started 21 Dec.
- id: 01MAD3R0H09H91BCBRCV6PNH55
  author: Steve Vine
  at: 2026-12-21T20:12:33.696564Z
  text: Merged (#2659). Container images, code repositories and cloud accounts that a scanner reports now become assets of their own kind by an asset rule, instead of waiting on Discovered for someone to add them one at a time. Each rule says which kind of asset it makes and can be previewed first. People still add systems, applications and datastores by hand, and the CSV import offers only those three. Not on staging yet; that waits for the testing session's deploy.
assignee: steve
label:
- feature
priority: medium
task_status: review
---
**Route stage 2: one asset register.** Needs ADR [0.1]. On the chain.

**Why**
32,916 findings on 1,021 targets wait on Unmatched, with no owner and no fix-by date. Most are Aikido's code repositories, containers and clouds, plus AWS and Azure resources discovery didn't place.

**Done when**
- Rules (by source, kind of target, name pattern or tag) make an asset of the right kind for each target automatically: image, repository, cloud account or resource. Its owner, criticality and business service come from the rule.
- Placing a target by hand still works for exceptions. "Ignore this target" stays.
- Unmatched holds only targets no rule or person has placed, and the count drops accordingly.
- Polaris can propose the rules from the targets waiting, as it does for discovery rules.