---
id: 01M8PKGZFHE8KS1BH0P33TGDRS
created: 2026-11-30T16:10:06.705347Z
updated: 2026-11-30T20:14:46.804987Z
type: task
title: The custom server checks list shows whether each check is On or Off for the company, not just Saved
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2324
sprint: sx39tkg
comments:
- id: 01M8PP82ED5PYQ80MJD8H8J5YB
  author: Steve Vine
  at: 2026-11-30T16:57:40.557131Z
  text: |-
    Built: PR #2330, on the chain after COM-2319.

    What people now see:
    - The State column says Draft, On (saved and switched on here) or Off (saved, not on here) for the company you're in. On and Off use the built-in checks' pills and colours; Draft stays yellow.
    - Sorting State goes Draft, On, Off. A State filter narrows the list and is kept in the address.
    - Switching a check on or off in its "For <company>" panel updates the list without a reload. Changing company shows that company's On and Off.
    - A check's own page shows Saved (or Draft), then On or Off for the company, at the top.
- id: 01M8Q1GGY1RKJ4ARYZ4R8TR5HY
  author: Steve Vine
  at: 2026-11-30T20:14:31.87323Z
  text: |-
    Pre-UAT: Passed (staging ed8bc253f, E2E Admin A, E2E Test Company).
    - The Server agent list shows ON, DRAFT and OFF, never "Saved".
    - State ▸ Off listed only the Off check; the address became ?tab=servers&sstate=off.
    - Switched CHC-32 on in its For E2E Test Company panel, saved and went back: the pill read ON. Off the same way: OFF. No reload needed.
    - A check's page shows Draft/Saved, then ON/OFF for E2E Test Company.
    - Second company (Test Company, looked only): CHC-28 and CHC-30 read OFF there (ON in E2E Test Company), CHC-29 DRAFT.
    Screenshots: ~/compass-uat/sprint-135/COM-2324/
assignee: steve
label:
- bug
priority: medium
task_status: review
---
**On the chain** (the list needs each check's on/off for the company: an API change). Steve, 30 Nov: switching a custom check off for a company (its **For *company*** panel) changes nothing in the Evidence Collection ▸ Server agent list. It still just says **Saved**, so you can't tell from the list which checks are actually being asked.

## Why
The list's state is the check's own, shared by every company: Draft until it's tried and saved, then Saved. Whether it's switched on is each company's own choice, and the list doesn't show that.

## What people see
- The list's state column shows, for the company you're in:
  - **Draft**: not tried and saved yet, so it can't be switched on;
  - **On**: saved, and switched on for this company, so its servers are asked it;
  - **Off**: saved, but not switched on here.
- On and Off use the same pills and colours as the built-in checks' on/off on the Coverage tab, so a custom check reads like a built-in one.
- Switch a check off or on in its **For *company*** panel, come back to the list, and the pill has changed straight away (no reload).
- Sorting by the state column sorts Draft, On, Off. A **State** filter (Draft, On, Off) narrows the list, kept in the address like the other list filters.
- Moving to another company shows that company's On and Off.
- The check's own page shows both at the top: Saved (or Draft), then On or Off for the company.

**Done when:** on staging, as E2E Admin A in E2E Test Company:
- A saved custom check switched on reads **On** in the list; switched off in its panel, it reads **Off** when you go back to the list.
- A Draft reads **Draft**.
- The State filter for Off shows only the switched-off ones.
- In a second company where the check was never switched on, it reads **Off**.