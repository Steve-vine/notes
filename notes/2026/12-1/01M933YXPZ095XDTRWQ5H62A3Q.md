---
id: 01M933YXPZ095XDTRWQ5H62A3Q
created: 2026-12-05T12:48:14.04782Z
updated: 2026-12-05T12:48:19.826606Z
type: task
title: On a phone, the Gaps list's frozen column header covers the first gap, so it can't be tapped
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2453
sprint: s5b5ggc
assignee: steve
label:
- bug
priority: high
task_status: active
---
**Fix-forward on the filter-bar series (COM-2446–2450)**, found by the Browser smoke after deploying 850b3a4af to staging (5 Dec 12:46, run 47519713155).

## What happens
At phone width (390 px), as admin A in E2E Test Company: Dashboard ▸ Gaps, then tap the first gap. The tap lands on the list's frozen column header instead: the header sits on top of the first row. The smoke test "the top bar fits a phone for admin a" (`app/e2e/tests/phone.spec.ts`, its four-steps-deep walk) fails with "<thead data-sticky> intercepts pointer events". It passed on the previous staging build (1ce6ecd41).

## What people see after the fix
- On a phone, and on any narrow window, every list's frozen head (views, filters, result bar and the column header) stays above the rows. Nothing covers a row, and the first row can be tapped.
- The same holds on the other lists that moved to the standard filter bar, not just Gaps: check the long ones on a phone (Gaps, Risks, Assessments queue, Vulnerabilities Register, Inventory Technology, Vendors).

## Done when
- The Browser smoke phone test passes on staging.
- A test catches a frozen column header overlapping the first row at phone width.

Independent; frontend only, no migration.