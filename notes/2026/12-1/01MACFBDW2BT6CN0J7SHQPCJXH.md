---
id: 01MACFBDW2BT6CN0J7SHQPCJXH
created: 2026-12-21T14:16:09.858572Z
updated: 2026-12-21T16:50:21.932358Z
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
assignee: steve
label:
- feature
priority: high
task_status: active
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