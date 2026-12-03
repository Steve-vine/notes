---
id: 01M8Y42W97MDQSW6E6CVFW6AB9
created: 2026-12-03T14:14:11.495516Z
updated: 2026-12-03T20:14:37.366116Z
type: task
title: 'A Security Dashboard page in Overview for the chosen company: six headline figures across Vulnerabilities, Incidents, Secrets and the Security Feed, each opening the list it counts, and each shown only to people who can see that area'
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2410
sprint: sy55wsa
comments:
- id: 01M8YBTSN4A6QCS7WHTS0DJJPP
  author: Steve Vine
  at: 2026-12-03T16:29:35.26795Z
  text: |-
    Done — merged to main in PR #2418 (https://github.com/RootCause-IT/compass/pull/2418). ADR 0193 records it.

    What people see:
    - A Security Dashboard in Overview, right after the Compliance Dashboard, with a button across to it and one back. Open to everyone inside; each card shows only to someone who can see its area, and someone who can see none of the four gets a short note.
    - Six cards for the company in the top bar, each opening the list it counts, filtered:
      - Open incidents (P1–P4 underneath; restricted ones count, as on Incidents ▸ Overview) → the register, Open
      - Notifications due within 24 hours or overdue (amber / red; says when the next is due) → Incidents ▸ Overview
      - Critical & high open, with the change since 30 days ago → the register's "Critical and high"
      - Vulnerabilities overdue, how many critical, and how many days the longest is past → the register, Overdue
      - Secrets overdue or expired, with how many fall due in 30 days → the register, Overdue
      - Feed items affecting us, known exploited and unread → the feed, filtered to those statuses
    - Every number comes from the same calculation the area's own page uses, so the card and the list it opens agree.

    Note: the Critical & high card first opened a new Severity choice I'd added to the register. COM-2412 points it at the register's existing "Critical and high" choice instead and removes the duplicate.

    Checked: backend lint, types and integration tests (each figure compared with its area's own page), the full frontend suite (five flowchart canvas tests fail only under parallel load and pass alone). Not yet on staging; it goes with the sprint.
- id: 01M8YRPV9PTS8REQT2S1HSYTNS
  author: Steve Vine
  at: 2026-12-03T20:14:37.365906Z
  text: |-
    Pre-UAT on staging (7ea6c59ad), 3 Dec, E2E Test Company: **Passed**.

    - **Menu:** Overview shows a Security Dashboard tile, with buttons across to and from the Compliance Dashboard.
    - **Cards against their lists (Admin A):**
      - Open incidents 4 → the register, Open: 4 incidents.
      - Critical & high open 50 → the register, "Critical and high only": 50.
      - Vulnerabilities overdue 2 → the register's "Overdue only (2)".
      - Secrets overdue or expired 1 → the register, Overdue: 1 secret.
      - Feed items affecting us 3,311 → the feed with those statuses: 3,311 items, 3,306 unread, as the card says.
      - Notifications due 7 (7 overdue) → Incidents ▸ Overview.
    - **Permissions:** no test account sees Vulnerabilities without Incidents, so I checked the reverse. E2E Analyst (Incidents only) gets just Open incidents and Notifications due. In the page's own API response the Vulnerabilities, Secrets and Feed blocks are left out (null), including in "Needs attention", "What changed" and the history.
    - Browser smoke green.

    Screenshots: ~/compass-uat/137/COM-2410/
assignee: steve
label:
- feature
priority: medium
task_status: review
---
**On the chain** (a new API for the dashboard's figures). It goes first in sprint 137 "Security Dashboard", and the other dashboard tasks stack on it. Steve asked for it on 3 Dec: a Security Dashboard drawing on Vulnerabilities, Incidents, Secrets and the Security Feed. Build it after COM-2409 (the rename), or alongside it. Mock-up: https://claude.ai/artifact/2NBMf8HvVJDY9bbxbtWzVG (idea 2 and idea 4 on the "Security Dashboard (one company)" board).

## Why
Each security area has its own page, and nothing shows them together. Someone running security for a company has to open four pages to see where things stand.

## What people see
- **A new page, Security Dashboard**, in the Overview menu next to the Compliance Dashboard. Its tile reads "Vulnerabilities, incidents, secrets and the security feed at a glance." It's for the company chosen in the top bar, like the Compliance Dashboard.
- **Header:** "Security Dashboard", a line saying what it covers, and a link across to the Compliance Dashboard. The Compliance Dashboard gets a matching link back.
- **Six headline figures**, each a card that opens its list already filtered:
  - **Open incidents**, with P1 / P2 / P3 / P4 underneath.
  - **Notifications due**: incident notifications due within 24 hours or overdue, with when the next is due. Amber when one is due, red when one is overdue.
  - **Critical & high open** vulnerabilities, with the change since 30 days ago.
  - **Vulnerabilities overdue**: past their fix-by date, with how many are critical and the oldest.
  - **Secrets overdue or expired**, with "due in 30 days" underneath.
  - **Feed items affecting us**: feed items matched to this company that are still open (possibly affects, versions not stated, or confirmed), with how many are known exploited and how many are unread.
- **Who sees what:** the page is open to anyone inside the organisation, as the Compliance Dashboard is. Each card shows only to people who can see its area. Someone who can see none of the four gets a short note saying so, and nothing else.
- **Restricted incidents** count in the figures, as they do on Incidents' own overview.

## Decisions to record
A new ADR (the next free number) on the Security Dashboard: one company at a time; open to every internal user, with each part gated by its area's view permission; what each headline figure counts; and that Compliance and Security are two pages, not tabs of one. This task's later siblings add to the ADR.

## Notes (technical)
- A single `GET /api/v1/security-dashboard?company=` returns a block per area, each left out (not zeroed) when the caller lacks that area's view permission. Reuse what exists: the vulnerability figures (`vulnerability_figures.py`), the incidents overview (`incident_overview.py`), the secrets due logic (`core/secrets/due.py`, which today is only counted in the browser) and the feed's match status.
- Frontend: a new `SecurityDashboardPage`, a `NAV_ITEMS` entry in Overview (gate null, internal only), the kit's `SummaryCards`, and links into each area's list with its filter set (the URL-backed filters).
- Add the page to the Browser smoke (ADR 0135) and the IA brief's Overview section.

**Done when:** on staging, as an admin in E2E Test Company, Overview shows a Security Dashboard tile. The page shows six cards whose numbers match each area's own page, and clicking each card opens the matching filtered list. A test account that can see Vulnerabilities but not Incidents sees no incident cards, and no incident figures in the page's API response. The Browser smoke is green.