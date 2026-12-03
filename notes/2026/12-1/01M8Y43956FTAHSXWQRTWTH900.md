---
id: 01M8Y43956FTAHSXWQRTWTH900
created: 2026-12-03T14:14:24.678735Z
updated: 2026-12-03T20:14:41.466725Z
type: task
title: 'The Security Dashboard''s "Needs attention now": one list across Vulnerabilities, Incidents, Secrets and the Security Feed, most urgent first, each line saying why it''s here and offering the one thing to do next'
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2411
sprint: sy55wsa
comments:
- id: 01M8YJR5Z54C59GEBC06TX7HMS
  author: Steve Vine
  at: 2026-12-03T18:30:29.604961Z
  text: |-
    Merged to main in PR #2419 (9c7e4fbb1). Not on staging yet; it goes there with the rest of sprint 137.

    What's there: the Security Dashboard's "Needs attention now", one list covering Vulnerabilities, Incidents, Secrets and the Security Feed.
    - Most urgent first, using the qualifying rules and order you confirmed.
    - Each line says why it's there and offers the one thing to do.
    - Items from an area the reader can't open aren't listed. The list says how many are hidden, and the count still includes them.

    CI note: backend tests failed twice, on two tests that don't touch the dashboard (a package download and a numbering race). The third run was green.

    Pre-UAT pass on staging to follow.
- id: 01M8YRPZ9TZ36KFPDHV209SJP4
  author: Steve Vine
  at: 2026-12-03T20:14:41.466502Z
  text: |-
    Pre-UAT on staging (7ea6c59ad), 3 Dec, E2E Test Company: **Passed**.

    Set-up, through the API as the E2E setup admin:
    - INC-220: P1, with a regulator notice due in 6 hours.
    - INC-221: a P2 restricted to its own team.
    - SEC-216: expired yesterday.
    - Already there: overdue critical VUL-1, and known-exploited feed matches.

    - **Admin A:** all four areas appear. Those past their deadline come first, oldest first: SEC-2, VUL-1, SEC-216 and others. Then INC-220 (due in 6 h), INC-221, then the feed's known-exploited and critical matches.
    - **Each line's action opens the right place:**
      - Record rotation → SEC-216.
      - Record notification → INC-220.
      - Open → VUL-1.
      - Confirm or rule out → the CVE-2025-59718 feed item.
    - **E2E Analyst (Incidents only, can't open restricted incidents):** no secret, vulnerability or feed lines. INC-221 isn't named; the list ends "+1 restricted incident you can't open". The Open incidents card still counts it (6, P2 1).
    - Browser smoke green.

    Screenshots: ~/compass-uat/137/COM-2411/
assignee: steve
label:
- feature
priority: medium
task_status: review
---
**On the chain** (it adds to the dashboard's API). Stacks on COM-2410. Sprint 137 "Security Dashboard", planned with Steve on 3 Dec. Mock-up: https://claude.ai/artifact/2NBMf8HvVJDY9bbxbtWzVG (idea 1 and idea 5).

## Why
The headline figures say how much needs doing. This list says what to do first, across all four areas, so nobody has to compare deadlines on four pages.

## What people see
- A **Needs attention now** panel under the headline figures. It shows the first 7 items, with "All N →" opening the full list on the same page.
- Each line has the area (Incident / Vulnerability / Secret / Security feed), its severity or state, its title (which opens it), a line saying **why it's here** ("Regulator notification due in 6 hours", "12 days past its fix-by date", "Expired 2 days ago") and **one action** that opens the right place ("Record notification", "Triage", "Confirm or rule out", "Record rotation", "Review").
- **What qualifies** (confirmed by Steve, 3 Dec):
  - Incidents: a notification due within 24 hours or overdue; P1 or P2 open; waiting for triage; review overdue.
  - Security feed: a known-exploited, or critical, item that possibly affects us and isn't yet confirmed or ruled out.
  - Vulnerabilities: critical or high past fix-by; an acceptance ending within 7 days.
  - Secrets: expired; overdue; owner left; due within 7 days.
- **Order** (confirmed by Steve, 3 Dec): anything overdue or past a deadline first, soonest deadline first. Then by severity (critical/P1 down), then oldest first.
- **Permissions:** a line shows only for an area you can see. Restricted incidents you can't open aren't named; a closing line says "+N restricted incidents you can't open".
- Nothing needing attention: "Nothing needs attention right now."

## Notes (technical)
- Build the list server-side in the dashboard API. Each area contributes items with a common shape (area, ref, title, reason, deadline, severity rank, action key and link), so the ordering is decided in one place and tested.
- Keep the rules as named constants per area (thresholds of 24 h and 7 days), and record them in the ADR started by COM-2410.
- Integration tests: the ordering across areas; permission filtering per area; restricted incidents counted but not named.

**Done when:** on staging in E2E Test Company, with a P1 incident whose notification is due today, an expired secret, an overdue critical vulnerability and a known-exploited feed match, all four appear in deadline order, and each action opens the right page. A test account without Secrets sees no secret line. An incident the account can't open shows only in the "+N restricted" line. The Browser smoke is green.