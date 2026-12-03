---
id: 01M8Y44V4RD3FSXTVKBKDQ88FT
created: 2026-12-03T14:15:15.864284Z
updated: 2026-12-03T20:14:56.269754Z
type: task
title: 'The Security Dashboard can show all companies at once: one row per company you can see, worst first, with the same headline figures, each company opening its own dashboard'
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2415
sprint: sy55wsa
comments:
- id: 01M8YNMXCAQ63280XNWCEDZRGZ
  author: Steve Vine
  at: 2026-12-03T19:21:08.234688Z
  text: |-
    Merged to main in PR #2424 (9ca01ede7). Not on staging yet; it goes there with the rest of sprint 137.

    What's there: a "This company / All companies" switch on the Security Dashboard.
    - All companies shows one row per active company, worst first by how much needs attention.
    - Each row carries that company's own dashboard figures: needs attention, open P1/P2, notifications due, critical & high open, vulnerabilities overdue, secrets overdue or expired, and known exploited.
    - Columns sort, and figures needing action are tinted.
    - Clicking a company's name opens its own dashboard.
    - A figure from an area the reader can't see shows as a dash. Archived companies aren't listed.
    - The 7/30/90 period switch shows only for "This company".

    My call against the task note, which asked for grouped per-area queries: each row is worked out by the same code as that company's own dashboard, so the two can never disagree. It's still one request from the screen. It measured about a quarter of a second for 13 companies, and a test fails if the work per company grows.

    Pre-UAT pass on staging to follow.
- id: 01M8YRQDRDQQ2YE1ED4ND8SRFF
  author: Steve Vine
  at: 2026-12-03T20:14:56.269522Z
  text: |-
    Pre-UAT on staging (7ea6c59ad), 3 Dec, as E2E Admin A: **Passed**.

    - **All companies:** four rows, most needing attention first: Test Company 4,574, E2E Test Company 326, Demo 3, Moneypenny 0.
    - **E2E Test Company's row matches its own dashboard:** 326 needs attention, 2 open P1/P2, 14 notifications due, 50 critical & high, 2 overdue, 2 secrets, 30 known exploited.
    - **Clicking "Demo"** opens Demo's own dashboard with the top bar switched to Demo, and its figures match its row: 3 / 1 / 4 / 0 / 0 / 0 / 0.
    - **Speed:** the request takes 1 to 1.7 s, and one large company's own dashboard about 1.8 s. The first load after the deploy took a few seconds longer (cold).
    - **Small cosmetic point, not a defect:** after opening a company the address ends in an empty "?scope=".
    - Browser smoke green.

    Screenshots: ~/compass-uat/137/COM-2415/
assignee: steve
label:
- feature
priority: medium
task_status: review
---
**On the chain** (a new cross-company API). Stacks on COM-2414. Raised while planning on 3 Dec; Steve kept it in sprint 137 the same day. Mock-up: https://claude.ai/artifact/2NBMf8HvVJDY9bbxbtWzVG (idea 7, the "All companies" board).

## Why
Today everything in Compass is one company at a time. Someone looking after security for the whole group has to switch companies to find the one in trouble.

## What people see
- A **This company / All companies** switch in the Security Dashboard's header.
- **All companies:** a table with a row per company the person can see. Its columns are Needs attention, Open P1 / P2 incidents, Notifications due, Critical & high open, Vulnerabilities overdue, Secrets overdue or expired, and Known exploited affecting us.
- Sorted by **Needs attention** (the most first). Every column can be sorted, and bad numbers are tinted red or amber.
- A company's name opens its own Security Dashboard and sets the top-bar company to it.
- A column shows only for an area the person can see.

## Notes (technical)
- A first cross-company endpoint, so it needs an ADR note: which companies a person "can see" (their company access). It must stay cheap with 10+ companies: one grouped query per area, never one call per company.
- Reuses the per-area counts from COM-2410 and the attention rules from COM-2411.

**Done when:** on staging, an admin with access to E2E Test Company and at least one other sees both rows. The numbers match each company's own dashboard, and clicking a company opens its dashboard with the top bar switched. The Browser smoke is green.