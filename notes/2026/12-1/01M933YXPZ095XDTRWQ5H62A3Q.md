---
id: 01M933YXPZ095XDTRWQ5H62A3Q
created: 2026-12-05T12:48:14.04782Z
updated: 2026-12-05T14:53:33.654523Z
type: task
title: On a phone, the Gaps list's frozen column header covers the first gap, so it can't be tapped
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2453
sprint: s5b5ggc
comments:
- id: 01M935HC6FYB27014N85DQ9WVQ
  author: Steve Vine
  at: 2026-12-05T13:15:47.27975Z
  text: |-
    Built and merged: PR #2452 (squash 88e1efdb4). Frontend only, no migration.

    Cause: on a phone, the filter bar made a long list's frozen head (title, cards, views, filters, result bar) nearly as tall as the screen. The rows' area shrank to almost nothing (67 px on Gaps, 29 px on Risks), about the height of the frozen column header, so the header lay over the first row. The fix is in the shared list frame, not Gaps alone.

    What people now see:
    - On a phone, every list always leaves room for its rows (about 9 rows). The column header sits above the first row and the first row can be tapped.
    - Where a list's head is taller than the screen, the screen scrolls first until the rows come into view, then the rows scroll under their frozen column header as before.
    - Same in a short or narrow desktop window: the rows never shrink to a sliver. At ordinary desktop sizes (1440×900, 1366×768) nothing changes; measured, and identical to before.
    - Between 576 and 768 px wide a few lists scroll the screen slightly (Gaps by 26 px, Risks by 112 px).

    Decision: rows keep at least 18rem (28rem on a phone). Letting the whole page scroll on a phone instead would lose the frozen column header, because wide tables need their own sideways scroll.

    Verified in real Chromium at 390×844 against staging's API with this build: the failing smoke test and a new one pass (phone spec 6/6). Tests: a new Browser smoke check, "the long lists keep their first row clear of their head on a phone" (Gaps, Risks, Assessments, Vulnerabilities, Technology, Vendors: room under the header, header above the first row, a tap lands on the row), plus a frame unit test. The conventions brief gained "The rows always keep room".

    Pre-UAT: the Browser smoke after the next staging deploy.
- id: 01M93B4D2PVDT24NY5MB9WEJH1
  author: Steve Vine
  at: 2026-12-05T14:53:33.654354Z
  text: 'Pre-UAT on staging 37dca109a (5 Dec 14:53): PASSED. The Browser smoke after the deploy is fully green (journeys 13/13, smoke 43/43, run 47531137988). That includes "the top bar fits a phone for admin a" (the four-steps-deep walk through Gaps that failed on 850b3a4af) and the new "the long lists keep their first row clear of their head on a phone" (Gaps, Risks, Assessments, Vulnerabilities, Technology, Vendors at 390 px).'
assignee: steve
label:
- bug
priority: high
task_status: review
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