---
id: 01M9BTMTZAAJYPPV3M8ZBBK0AJ
created: 2026-12-08T21:58:36.26619Z
updated: 2026-12-08T23:35:54.756011Z
type: task
title: 'New Posture Dashboard in Overview: for now, one panel listing every failing check for the company, each linking to the check'
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2480
sprint: sb9n123
comments:
- id: 01M9BXB1GHNQT9744C97T1S4H1
  author: Steve Vine
  at: 2026-12-08T22:45:41.009495Z
  text: |-
    Merged as PR #2474 (frontend only, no API change). New page: Overview ▸ Posture Dashboard, after Security Dashboard, open to everyone, pinnable and in Find a page. Its first panel, Failing checks · N, lists every enabled Non-compliant check: its ID and name (the row opens the check), what it found, Failing since, its controls, and whether it raises a gap (with the open gap's ID). It opens longest-failing first and every column sorts. View all opens All checks at Non-compliant, the same list, so the counts match. With nothing failing it shows a green tick and "No failing checks". Someone who can't see Evidence Collection gets no panel, just "There's nothing on this dashboard your role can see yet." The Browser smoke now opens the dashboard for every account whose menu shows it.

    One limit: "Failing since" is the date of the check's latest finding, not the day it first failed (a built-in check's date resets when what it finds changes; a collected check's is its latest capture), so it reads "Non-compliant since its latest finding". COM-2481 makes it the true first-failed date. Goes to staging with the rest of this batch; pre-UAT follows.
- id: 01M9C070M319PCSS0HBZ6RPHP0
  author: Steve Vine
  at: 2026-12-08T23:35:54.75578Z
  text: |-
    Pre-UAT: Passed. Staging ba2a75e94, E2E Test Company, 8 Dec 23:34–23:36. The Browser smoke's new dashboard pass was green for every account too.
    As E2E Admin A:
    - Menu ▸ Overview lists Compliance Dashboard, Security Dashboard, then Posture Dashboard with "Failing checks and other posture signals at a glance."
    - /posture-dashboard shows "Failing checks · 15", oldest first (CHB-31, 28 Nov … CHB-4, 8 Dec). Each row shows what was found, Failing since, its controls and Raises a gap, with the gap's ID where one is open (e.g. CHB-17 GAP-236).
    - View all opens All checks at Non-compliant: "15 of 42 checks match", the same 15 checks.
    - Sort by Check orders by ID (CHB-1, 3, 4, 6, 10…).
    - Clicking anywhere in CHB-4's row opens No dormant accounts, with the trail "Posture Dashboard › No dormant accounts".
    As E2E Vendor Admin (no Evidence Collection): the page shows "There's nothing on this dashboard your role can see yet." No panel, no error.
    Not checked here: a check leaving the list on its next passing run (no check could be made to pass on staging without changing real settings); the list is All checks' Non-compliant set, which already follows each run. "Failing since" is still the latest finding's date until COM-2481.
    Screenshots: ~/compass-uat/sb9n123/COM-2480/.
assignee: steve
label:
- feature
priority: medium
task_status: review
---
Steve, 8 Dec, using production. He wants a new dashboard called Posture. For now its only element is a list of every failing check, each one linking to the check itself. More panels will follow later.

## What people see
- **In the menu**: a new entry, **Posture Dashboard**, in the **Overview** group after Compliance Dashboard and Security Dashboard. It has its own icon and the note "Failing checks and other posture signals at a glance." Its address is `/posture-dashboard`. It can be pinned like any page.
- **The page**: the standard page header "Posture Dashboard", for the company chosen at the top, like the other dashboards. With no company chosen, it says "Select a company to see its posture." as the other company pages do.
- **One panel, Failing checks**, listing every enabled check for the company whose state is **Non-compliant**. That covers every type the All checks tab lists: Compass's own built-in checks, collected checks, server agent checks and any others. Disabled checks and checks that are Unchecked / Couldn't tell aren't listed.

**Each row shows:**
- The check's reference (e.g. CHB-4) and name, as a link. The whole row follows it, and it opens the check's own page.
- What it found, e.g. "181 enabled accounts of 1,281 not signed in for 90 days".
- **Failing since**, the date it started failing.
- Its controls (e.g. IDM.5, IDM.6).
- Whether it raises a gap.

**The list itself:**
- It opens with the longest-failing first. Columns sort as in every list.
- The panel heading carries the count, "Failing checks · 7". A **View all** link opens Evidence Collection → All checks filtered to Non-compliant.
- **When nothing is failing**, the panel says "No failing checks" with a green tick.

**Who sees it:** the page is open to every internal person, as the other dashboards are. The panel shows only to someone who can see Evidence Collection. Anyone else sees the page with a line saying there's nothing on it they can see yet.

## Done when
- [ ] Posture Dashboard is in the menu's Overview group after Security Dashboard, can be pinned and found with Find a page, and opens at /posture-dashboard.
- [ ] For E2E Test Company on staging, the panel lists exactly the checks All checks shows at Non-compliant: same count, same checks. Each row opens that check's page.
- [ ] A check that starts passing leaves the list on its next run. A check that's switched off isn't listed.
- [ ] Sorting works on every value column. The default is longest-failing first.
- [ ] With nothing failing, the panel shows "No failing checks".
- [ ] Someone who can't see Evidence Collection sees no panel, and no error.
- [ ] `screen-conventions.test.ts` passes. The Browser smoke covers the new page for each test account.
- [ ] On production after release, Moneypenny's list matches its All checks Non-compliant view (CHB-4 among them).

## Notes (implementation)
- Likely independent, as frontend only. The All checks tab already gets each check's state, what it found, since, controls and Raise a gap from the checks list for a company (`pages/ChecksPage.tsx`; CoverageTab's "All checks, filtered to Non-compliant", ~line 65). Reuse that query, filtered to `non_compliant` and enabled.
  - If "since" isn't in that list response, add it. That's an API change, which puts this on the chain.
- New route and page beside `SecurityDashboardPage` (`App.tsx` ~line 514), and a `NAV_ITEMS` entry in `components/nav.ts` after Security Dashboard (group Overview, gate null). The panel decides its own audience by the Evidence Collection view permission, as the Security Dashboard's cards do (ADR 0193).
- The panel is a list in a card, so it uses the cut-down standard list form (IA brief, *Lists in windows, cards and record pages*) with `SortableTh` and `useClientSort`. The list is short enough to sort client-side.
- Build the page as a dashboard that will gain panels, not as a one-off list.
- "This company / All companies" isn't in scope. The Security Dashboard has it, and it can come later if Steve wants it.
