---
id: 01MACFBJSS8F0VMQQJHBQCJQ16
created: 2026-12-21T14:16:14.905443Z
updated: 2026-12-22T10:54:06.825335Z
type: task
title: '[2.2] One machine, one record: a server seen by Devices feeds joins its technology asset automatically'
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2663
sprint: shmmcvn
blocked_by:
- 01MACFAAFNQ6W2B3B9PNZ7MK95
comments:
- id: 01MACJWR3KJVRSTVZJ0P4N16JW
  author: Steve Vine
  at: 2026-12-21T15:18:03.123114Z
  text: Track 1 (asset register) — first of the track's register work. Built by the Track 1 builder started 21 Dec.
- id: 01MAD0KBHKPYQ3DV610360AZS2
  author: Steve Vine
  at: 2026-12-21T19:17:35.411108Z
  text: 'Merged (#2654). One machine, one record: when a server the Devices feed reports is a technology asset already, it joins that asset by itself and no longer turns up as a separate device. If two records look like the same machine but aren''t, a person can mark them apart, and Compass leaves them apart from then on. Not on staging yet; that waits for the testing session''s deploy.'
- id: 01MAEP65Z9GB8HD3G9PRREXJ4F
  author: Steve Vine
  at: 2026-12-22T10:54:06.824903Z
  text: |-
    Pre-UAT pass, 22 Dec (staging d8ad002dc), E2E Test Company as E2E Admin A: Couldn't check.

    Steps and what I saw:
    - E2E has no server that a Devices feed reports which is also a technology asset already, so I couldn't see a join happen or "mark apart".
    - The fake Automox server E2E-SRV-01 is correctly no longer a device: Inventory ▸ Devices (and Polaris, gone devices included) has no SRV device. It isn't a technology asset either, which is right with nothing to join.
    - A side note, not this task: AST-95 "E2E-LT-03" is a technology asset linked by hand to device E2E-LT-03 (audit trail: "linked AST-95 to its device E2E-LT-03"). Its Sources and coverage card shows "Endpoint baseline · 22 Dec 2026", even though "No source has seen this technology asset".

    For Steve: on production after the release, check that a server Automox or SentinelOne reports and the directory or agent also knows shows as one technology asset with both sources, and no longer as a device.

    No screenshots.
assignee: steve
label:
- feature
priority: high
task_status: review
---
**Route stage 2: one asset register.** Needs ADR [0.1]. On the chain.

**Why**
The same server can appear several times:
- as a technology asset from the directory, the agent, AWS or Azure;
- as a device from Automox or SentinelOne.

Today a person links them by hand, one at a time (the Entra device link, COM-1762 / COM-2604). Findings and facts then sit on two records.

**Done when**
- A machine any source reports is joined to one asset when the identity is certain: serial number, Entra ID device ID, agent ID, cloud resource ID, or a host name only one asset has. Each join records how it was made.
- Anything less certain is a "Same asset?" suggestion. A person merges, splits or says "not the same", with a reason, as Devices does today.
- A server shows every source's answers together: Automox patches, SentinelOne protection, agent facts, cloud facts.
- Existing manual links are kept and become ordinary joins.