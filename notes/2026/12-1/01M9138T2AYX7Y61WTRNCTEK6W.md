---
id: 01M9138T2AYX7Y61WTRNCTEK6W
created: 2026-12-04T17:57:40.554413Z
updated: 2026-12-04T17:57:46.513817Z
type: task
title: A discovery rule on a tag with no value matches nothing; it should match the tag with any value
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2433
sprint: s5b5ggc
assignee: steve
label:
- bug
priority: medium
task_status: backlog
---
**From Steve's testing on production, 4 Dec**, while setting up rules for the new AWS account "Production" (826764636751).

## What happens
- A discovery rule's tag condition with **only a tag key** (no value) matches nothing.
  - Previewing "tag `kubernetes.io/cluster/cluster-envproductionukpri-ekscluster`", then discard: **would file 0**.
- The same key **with its value** (`owned`) matches 8 resources: the cluster's load balancer and its 7 nodes.
- The rule form and Polaris both describe the value as optional ("tag_value for an exact value"), so a key on its own should mean "carries this tag, whatever its value".
- The key has `/` and `.` in it. It may be worth checking whether key-only matching works for a plain key like `Name`, to see if it's every key or only these.

## Expected
- A rule with a tag key and no value matches every resource carrying that tag, whatever its value, including an empty one.
- Preview, apply and every later read agree.

## Done when
- On staging, a rule with only a key, such as `kubernetes.io/cluster/<cluster>` or a plain `Name`, previews and files every resource carrying the key.
- Adding a value still narrows it to exact matches.
- Tests cover key-only matching, including keys with `/`, `.` and `:` (`aws:eks:cluster-name`).