---
id: 01MBATN03JQMG8J89GSVBBZKXW
created: 2027-01-02T09:10:50.738145Z
updated: 2027-01-02T09:10:52.812113Z
type: task
title: Call "Critical, known exploited, internet-facing" Emergency, with the full description as a tooltip
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2846
sprint: svc4rgm
assignee: steve
label:
- improvement
priority: medium
task_status: backlog
---
**Steve, 2 Jan 2027:** change the label for "Critical, known exploited, internet-facing" vulnerabilities to "Emergency", with the full description as a tooltip.

## To do
1. Show **Emergency** wherever that label is shown. Hovering or focusing it says "Critical, known exploited, on an internet-facing system".
   - Vulnerabilities ▸ Overview
   - Inventory ▸ Overview: Patching against targets ("Emergency (2 days)") and Patching SLA by month
   - Admin's fix-by targets, including the days field's name
2. Polaris and the fix-by targets' history say Emergency too. With no tooltip there, give the description beside it the first time.
3. Sentences that explain the rule keep their wording, such as "2 for a known-exploited Critical on an internet-facing system" on the Patch level card, and the note on a vulnerability's page.

## Know before
- Only the name changes. It is still not a severity: these stay Critical, and the target, figures, filters and links don't change. Keep the stored key `critical_exploited_internet_facing`, so saved links and past records still work.
- The label is written separately in `inventory/targets.ts`, `admin/VulnerabilityFixTargetsRubricSection.tsx`, `core/fix_targets.py` and `assistant/tools/vulnerabilities.py`. Keep one wording on each side.
- The tooltip must work from the keyboard and not rely on hover alone. In a chart's legend, check it can be reached.
- Update the table in `brief/rubrics.md`.

## Done when
- No screen shows the long label except in the tooltip and the explaining sentences.
- The tooltip appears on hover and on keyboard focus.
- Every figure and the list it opens are as before.