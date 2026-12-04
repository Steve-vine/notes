---
id: 01M919WTATWRGGDWQYD6NVPRAR
created: 2026-12-04T19:53:27.642922Z
updated: 2026-12-04T19:54:21.661577Z
type: task
title: 'Vulnerabilities Overview: the unmatched line says how many targets hold the findings, matching the Unmatched tab''s count'
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2435
sprint: s5b5ggc
comments:
- id: 01M919YF2XDZWCKTSW36GFFVH5
  author: Steve Vine
  at: 2026-12-04T19:54:21.661358Z
  text: 'Wording change agreed with the building session (4 Dec): Compass''s house rule is no em dashes in new screen text, so the second clause becomes its own sentence. The line reads "45,521 findings on 505 targets aren''t on a technology asset yet. They aren''t counted below until they''re placed." Pre-UAT checks against this wording.'
assignee: steve
label:
- improvement
priority: low
task_status: active
---
**From Steve's testing on production, 4 Dec.**

## What happens
- The Vulnerabilities **Overview** tab says, at the top, "45521 findings aren't on a technology asset yet", linking to the Unmatched tab.
- The **Unmatched** tab says **505**.
- Both are right. The Overview counts findings; the Unmatched tab counts **targets**, the things the findings are about (a server, an image, a repository, a cloud account). But side by side they read as a contradiction, and Steve asked which was wrong.

## What people see
- The Overview line names both numbers, in the tab's own words:
  - "45,521 findings on 505 targets aren't on a technology asset yet — they aren't counted below until they are placed."
  - Singular forms: "1 finding on 1 target isn't…"; "12 findings on 1 target aren't…"
- **Numbers get thousands separators** ("45,521"), as elsewhere.
- **The link stays** on the line, to the Unmatched tab.
- If the Unmatched tab's own count is labelled ("505"), check it says what it counts, e.g. "505 targets", so the two words agree.
- Polaris's answer about unmatched findings (vulnerabilities_list_unmatched / the figures tool) uses the same pairing where it gives a count.
- A target that is ignored is counted on neither side, as now.

## Done when
- On staging, the Overview line shows findings and targets, and its target count equals the Unmatched tab's count.
- The numbers are formatted with separators.
- Tests cover the plural and singular wording.

Independent: no migration. It's an API change only if the Overview's figures don't already carry the target count.