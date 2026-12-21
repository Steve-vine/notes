---
id: 01MACFBJSS8F0VMQQJHBQCJQ16
created: 2026-12-21T14:16:14.905443Z
updated: 2026-12-21T19:17:33.770488Z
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