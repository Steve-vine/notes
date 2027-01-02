---
id: 01MBATN03JQMG8J89GSVBBZKXW
created: 2027-01-02T09:10:50.738145Z
updated: 2027-01-02T11:41:39.103323Z
type: task
title: Call "Critical, known exploited, internet-facing" Emergency, with the full description as a tooltip
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2846
sprint: svc4rgm
comments:
- id: 01MBAYVV36QJAB6EB69NFGR8HC
  author: Steve Vine
  at: 2027-01-02T10:24:29.286432Z
  text: |-
    Done in PR #2815, merged to main 2 Jan 2027 (not yet on staging).

    The target "Critical, known exploited, internet-facing" is now called Emergency everywhere it is named: Patching against targets, Patching SLA by month, the Patching filters, the fix-by targets in Admin, the activity log and Polaris. Pointing at the name, or reaching it with the keyboard, shows what it stands for: "Critical, known exploited, on an internet-facing system".

    The name only: its days, what falls under it and every figure are unchanged.
- id: 01MBB394CZ0JMJGNJF4P8CHFFT
  author: Steve Vine
  at: 2027-01-02T11:41:39.103162Z
  text: |-
    Pre-UAT on staging (28e87d0a5), E2E Test Company: **Passed**

    - The target is called Emergency on Inventory ▸ Overview, Vulnerabilities ▸ Overview and Admin ▸ Rubrics ▸ Fix-by targets; the old wording is gone from the Vulnerabilities Overview.
    - Hovering over it says "Critical, known exploited, on an internet-facing system".

    Screenshots: ~/compass-uat/svc4rgm/COM-2846/
assignee: steve
label:
- improvement
priority: medium
task_status: review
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