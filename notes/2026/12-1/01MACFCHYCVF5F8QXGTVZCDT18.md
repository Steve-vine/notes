---
id: 01MACFCHYCVF5F8QXGTVZCDT18
created: 2026-12-21T14:16:46.796148Z
updated: 2026-12-21T20:14:29.183166Z
type: task
title: '[3.2] Every vulnerability says how it''s known: Detected, Exact, Confirmed or Possible, and only the first three count'
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2668
sprint: shmmcvn
blocked_by:
- 01MACFAJBEV8FP9054MA8JM8SF
comments:
- id: 01MACJXNA31S5DYA61E8CSA49P
  author: Steve Vine
  at: 2026-12-21T15:18:33.027538Z
  text: Track 2 (software and matching), once COM-2662 and COM-2663 from Track 1 are on main. Built by the Track 2 builder started 21 Dec.
assignee: steve
label:
- feature
priority: high
task_status: active
---
**Route stage 3: evidence and coverage.** Needs ADR [0.2]. On the chain.

**Done when**
- Each vulnerability carries its evidence:
  - **Detected:** a source checked the machine (Automox, Defender, Inspector, Nessus, Aikido).
  - **Exact:** Version match against Microsoft's or a distribution's fixes.
  - **Confirmed:** inferred, and the product, release line and numbering all agree.
  - **Possible:** inferred, with the reason it couldn't be confirmed.
- A record with several sightings shows each, and takes the strongest evidence.
- **Possible** ones are listed and can be reviewed, but don't get a fix-by date and don't count towards Overdue, the Overview figures, the Security Dashboard or compliance checks. The other three do.
- An evidence pill appears on every record and row, with a Register filter by evidence.
- The change in the headline figures when Possible stops counting is shown once, with an explanation on the Overview, so the trend's step isn't read as a fix.