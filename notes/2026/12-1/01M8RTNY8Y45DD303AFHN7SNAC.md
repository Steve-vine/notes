---
id: 01M8RTNY8Y45DD303AFHN7SNAC
created: 2026-12-01T12:53:38.206577Z
updated: 2026-12-02T01:16:21.596689Z
type: task
title: Inventory's Discovered tab counts software awaiting a decision as well as resources, "Discovered (0/54)", and the Resources / Software switch shows each count
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2336
sprint: s5b5ggc
comments:
- id: 01M8S4V962D5NYFX067NVWN3P8
  author: Steve Vine
  at: 2026-12-01T15:51:18.978024Z
  text: |-
    Built and merged: PR #2346 (7ca6b9bb9 on main). Screen only, no migration or API change.

    What people now see:
    - Inventory ▸ Discovered's count reads resources first, then software: "Discovered 0/54". Hovering it says "0 resources and 54 pieces of software awaiting a decision", with singular words for 1.
    - When both are 0, the tab shows no count.
    - The Resources / Software switch shows each view's own count ("Resources 0", "Software 54").
    - Both counts fall as decisions are made, with no reload. Deciding on a resource or applying a discovery rule also refreshes the software count, because a new asset can bring software with it.
    - Opening the tab with no resources waiting but software waiting goes straight to the Software view. Choosing Resources from there stays on Resources. A link into Resources, for example from Vulnerabilities ▸ Unmatched or an action, still opens Resources.

    Notes:
    - The software number counts like the Software view's default "Awaiting a decision" (Linux distributions' own packages left out), the same number the Actions row uses.
    - The Browser smoke now finds tabs by their label rather than their visible text. Tabs whose count has a hover, such as Discovered and Security Feed's "unread" tabs, were being skipped silently and are now walked, so the next smoke may surface something on Security Feed tabs it never opened before.
    - Checked in Vitest. The "Done when" staging steps come with the pre-UAT pass after the sprint is deployed.
- id: 01M8T55X6WC5Z3A6WKAFMTABZV
  author: Steve Vine
  at: 2026-12-02T01:16:21.59648Z
  text: |-
    Pre-UAT: **Passed, except** "both 0, no count": Couldn't check (staging 958a8994e, E2E Admin A, E2E Test Company).

    - **The tab's count: Passed.** It read **Discovered 3/60**, and the hover says "3 resources and 60 pieces of software awaiting a decision". With one resource left it said "1 resource and 60 pieces of software …" (singular).
    - **The switch: Passed.** It shows "Resources 3" and "Software 60".
    - **Deciding software: Passed.** I discarded libmd0 (with a reason). The tab went to 3/59 and the switch to Software 59 straight away, with no reload. I restored it afterwards and it went back to 3/60.
    - **Resources falling: Passed.** As I attached and discarded the three CRM-account resources, the count went 2/60, 1/60 and 0/60.
    - **Opening with no resources waiting: Passed.** At 0/60, opening Inventory ▸ Discovered went straight to the Software view. Choosing Resources from there stayed on Resources and showed its empty state.
    - **Both at 0, no count: Couldn't check.** It would mean deciding all 60 pieces of software. Vitest covers it.
    - Browser smoke on this build is green.

    Screenshots: ~/compass-uat/sprint-136/COM-2336/
assignee: steve
label:
- bug
priority: medium
task_status: review
---
**Independent** (screen only: both views already know how many are awaiting a decision). Steve, 1 Dec, testing production.

## What's there now
Inventory ▸ **Discovered** has two views, **Resources** (what the connections found) and **Software** (software found on technology assets). The tab's count only counts resources awaiting a decision. mpwxautomate has 54 pieces of software awaiting a decision and no resources, so the tab reads **0** and the 54 are easy to miss.

## What people see
- The tab counts both, resources first and software second, in Steve's format: **Discovered (0/54)**. Hovering the count says "0 resources and 54 pieces of software awaiting a decision".
- When both are 0, no count shows, as for any tab with nothing waiting.
- The **Resources / Software** switch on the tab shows each view's own count ("Resources 0", "Software 54"), so the two numbers in the tab's count are easy to match up.
- Both counts change as decisions are made, without a reload, like the resources count today.
- Opening the tab with nothing in Resources but software waiting goes straight to the Software view.

**Done when:** on staging, as E2E Admin A in E2E Test Company, the Discovered tab's count shows resources/software awaiting a decision and the hover names both; the switch shows each count; deciding one piece of software lowers the second number; with both at 0 there's no count; and the Browser smoke crawl still walks both views.