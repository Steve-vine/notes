---
id: 01M9138T2AYX7Y61WTRNCTEK6W
created: 2026-12-04T17:57:40.554413Z
updated: 2026-12-04T23:20:26.679697Z
type: task
title: A discovery rule on a tag with no value matches nothing; it should match the tag with any value
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2433
sprint: s5b5ggc
comments:
- id: 01M91B992914PJWFHSSS78XDWX
  author: Steve Vine
  at: 2026-12-04T20:17:44.52092Z
  text: |-
    Built and merged: PR #2430 (185db8086), 4 Dec 20:16 UTC. No migration.

    What people now see:
    - A discovery rule with a tag and no value takes every resource carrying that tag, whatever its value (an empty value too): kubernetes.io/cluster/<cluster>, Name or aws:eks:cluster-name on their own now file resources instead of nothing.
    - A tag with a value still matches only that exact value, capitals included. Production rules 3, 5 and 7 (cluster tag = owned) keep filing exactly what they file today.
    - Preview, Apply and the filing on every read use the one matcher, so they agree.
    - Rules saved earlier with a tag and an empty value now count as "any value"; no rule was rewritten.
    - A key-only rule reads "Everything tagged Name (any value) → …"; the form's Tag value hint says "Matched exactly, capitals included. Leave it empty to match the tag with any value." Polaris's rule tools say the same.
    - Polaris can change just a rule's value and keep its tag (before, the value was dropped, which would now have silently widened the rule).

    Notes: the cause was "no value" saved as an empty value and compared exactly; tags themselves were fine on AWS, Azure and GCP. A rule can no longer match only an empty-valued tag. Polaris's "rule like these" prefers a shared tag with a value over an empty one. The PR also moved DOMPurify to 3.5.1 (advisory GHSA-hrxw-jjj6-2g2j published today broke every PR's dependency scan).

    Pre-UAT on staging after deploy: a key-only rule previews and files every resource with the key; adding a value narrows it.
- id: 01M91NQT9Q7HR7TMKQZQPP4E1V
  author: Steve Vine
  at: 2026-12-04T23:20:26.679472Z
  text: |-
    Pre-UAT on staging a143ce52e (4 Dec): **Partly couldn't check** (preview Passed; Apply and later filing not checked).
    Steps: E2E Test Company has no tagged cloud resources, so Polaris's read-only rule preview was used against Test Company's AWS data (no rule saved); E2E Admin A opened Discovered ▸ Rules ▸ New rule, typed a tag, closed without saving.
    Seen (would file): Name alone 21; Name = cluster-envstaginguk-ekscluster 1; kubernetes.io/cluster/cluster-envstaginguk-ekscluster alone 6; same key = owned 6; = OWNED 0; aws:eks:cluster-name alone 9; = cluster-envstaginguk-ekscluster 5. A key alone matches any value, a value narrows it, capitals count. Form hint: "Matched exactly, capitals included. Leave it empty to match the tag with any value."
    Couldn't check: Apply and filing on later reads (need a saved rule on a real connection). **Steve:** after release, save a key-only rule (e.g. kubernetes.io/cluster/<cluster>) on production and check it files the same resources at the next read.
    Screenshot: ~/compass-uat/sprint-136/COM-2433/rule-form-hint.png
assignee: steve
label:
- bug
priority: medium
task_status: review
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