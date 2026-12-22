---
id: 01MACFBDW2BT6CN0J7SHQPCJXH
created: 2026-12-21T14:16:09.858572Z
updated: 2026-12-22T10:53:30.552612Z
type: task
title: '[2.1] Any asset can hold vulnerabilities: laptops, desktops and mobiles in the register with owners and fix-by dates'
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2662
sprint: shmmcvn
blocked_by:
- 01MACFAAFNQ6W2B3B9PNZ7MK95
comments:
- id: 01MACJWPZAEEBFZ5RW7M7P1SNA
  author: Steve Vine
  at: 2026-12-21T15:18:01.962659Z
  text: Track 1 (asset register). Built by the Track 1 builder started 21 Dec.
- id: 01MAD21AJADZ48K5M5SYA6TJV6
  author: Steve Vine
  at: 2026-12-21T19:42:41.738465Z
  text: 'Merged (#2657). A vulnerability can now sit on a device (a laptop or desktop) as well as on a technology asset or company-wide. It gets an owner and a fix-by date like any other: the owner is the IT owner of endpoints, which you set in Inventory ▸ Settings. Nothing raises device findings by itself yet; later tasks in the route do that. Not on staging yet; that waits for the testing session''s deploy.'
- id: 01MAEP52HR24SMA87WHKREB18F
  author: Steve Vine
  at: 2026-12-22T10:53:30.552355Z
  text: |-
    Pre-UAT pass, 22 Dec (staging d8ad002dc), E2E Test Company as E2E Admin A: Passed.

    Steps and what I saw:
    - I turned on the endpoint baseline's "Workstation disks are encrypted" check (COM-2681). It raised VUL-938 on DEV-994 · E2E-LT-05 and VUL-939 on DEV-2137 · E2E-MAC-04.
      - Each has an owner (E2E Admin A) and a fix-by date (5 Jan 2027, 14 days left).
      - The Register's System column names the device.
    - LT-05's window has a Vulnerabilities section ("Vulnerabilities 1", VUL-938 "The device's disk isn't encrypted") and an "Open in Vulnerabilities →" link.
      - The link opens the Register reading "1 of 899 open vulnerabilities match · Showing those on DEV-994 · E2E-LT-05", with "Show all devices".
    - The Register's On filter offers Endpoints (2), Systems and company-wide (897), Servers (0), Cloud accounts (0), Images (0) and Repositories (0).

    A question for Steve, not filed as a bug: Servers reads 0 while technology-asset servers have findings. They count under Systems and company-wide. If Servers is meant to include them, that's worth a look.

    I didn't check the owner coming from the Inventory IT owner as distinct from the fallback owner: both are E2E Admin A here.

    Screenshots: ~/compass-uat/sprint-144/COM-2662/
assignee: steve
label:
- feature
priority: high
task_status: review
---
**Route stage 2: one asset register.** Needs ADR [0.1]. On the chain.

**Why**
Today a vulnerability can sit only on a technology asset or company-wide, so no finding can sit on a device. Automox already reports missing updates on 1,125 devices, and the register can't hold them.

**Done when**
- A vulnerability can sit on a device (an endpoint). Its owner comes from the device's owner rule (by default its primary user's manager or the IT owner, per Inventory settings), and its fix-by date from the company's targets, as for systems.
- A device shows its vulnerabilities on its own page, and the Register can filter to endpoints, servers or any kind.
- Fix-by, Overdue, the Overview figures and the Security Dashboard count them. Endpoint findings can be shown separately or together, so the jump in figures is explained when the first source lands.
- Restore, export and Polaris's vulnerability tools handle findings on devices.
- Nothing is raised yet: this makes room. Sources come in [6.1].