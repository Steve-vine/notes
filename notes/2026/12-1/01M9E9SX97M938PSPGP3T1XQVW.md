---
id: 01M9E9SX97M938PSPGP3T1XQVW
created: 2026-12-09T21:01:59.975681Z
updated: 2026-12-09T22:48:02.780809Z
type: task
title: On a phone, Vulnerabilities ▸ Register scrolls sideways (Browser smoke, staging 1784bb370)
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2487
sprint: sb9n123
comments:
- id: 01M9EFW1P3KT6EPB0ZGJADBSJM
  author: Steve Vine
  at: 2026-12-09T22:48:01.474894Z
  text: |-
    Pre-UAT: **Passed** on staging 40d10d6b5. The Browser smoke is green, including the phone check of the Register that failed before. Tested as e2e-admin-a in E2E Test Company, 786 issues, at a 390 × 844 phone screen. Screenshots are in ~/compass-uat/sb9n123/COM-2487/.

    - **Page 1:** the page bar reads "1–50 of 786 issues ← Previous 1 2 3 … 16 Next →".
    - **Page 10:** it keeps only the ends and the page being read: "← Previous 1 … 10 … 16 Next →".
    - **No sideways panning:** the page is exactly as wide as the screen (390 of 390). The page bar fits inside it (362 of 362). (01, 02)
assignee: steve
label:
- bug
priority: medium
task_status: review
---
Found by the Browser smoke after COM-2483 went to staging (9 Dec, 1784bb370; run 48401714001, failed twice in a row). `phone.spec.ts` › "the long lists keep their first row clear of their head on a phone": **/vulnerabilities?tab=register: the page scrolls sideways**. All other 41 screens passed.

The last green smoke was 8 Dec (499401fdd). No change since then touches Vulnerabilities, so it is most likely something in E2E Test Company's register on staging (a long title, system or reference) that a register row doesn't wrap on a phone.

## Done when
- [ ] On a phone-width screen the Vulnerabilities register never scrolls sideways, whatever is in its rows (long unbroken words wrap or shorten).
- [ ] The Browser smoke is green again on staging.