---
id: 01M9E9SX97M938PSPGP3T1XQVW
created: 2026-12-09T21:01:59.975681Z
updated: 2026-12-09T21:02:03.65971Z
type: task
title: On a phone, Vulnerabilities ▸ Register scrolls sideways (Browser smoke, staging 1784bb370)
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2487
sprint: sb9n123
assignee: steve
label:
- bug
priority: medium
task_status: todo
---
Found by the Browser smoke after COM-2483 went to staging (9 Dec, 1784bb370; run 48401714001, failed twice in a row). `phone.spec.ts` › "the long lists keep their first row clear of their head on a phone": **/vulnerabilities?tab=register: the page scrolls sideways**. All other 41 screens passed.

The last green smoke was 8 Dec (499401fdd). No change since then touches Vulnerabilities, so it is most likely something in E2E Test Company's register on staging (a long title, system or reference) that a register row doesn't wrap on a phone.

## Done when
- [ ] On a phone-width screen the Vulnerabilities register never scrolls sideways, whatever is in its rows (long unbroken words wrap or shorten).
- [ ] The Browser smoke is green again on staging.