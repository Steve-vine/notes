---
id: 01MACFCHYCVF5F8QXGTVZCDT18
created: 2026-12-21T14:16:46.796148Z
updated: 2026-12-22T10:54:36.510346Z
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
- id: 01MADAWFKR5VT0SJ0DZN2A20A4
  author: Steve Vine
  at: 2026-12-21T22:17:20.24882Z
  text: |-
    Merged: PR #2664 (2d6187855). Migration 1068_vulnerability_evidence.

    What changed
    - Every vulnerability, and each source's sighting of it, now says how it's known: Detected (a tool found it on the machine), Exact (Version match against the distribution's own fixes), Confirmed (inferred from the software, with something confirming it, such as the Security Feed or a known-exploited advisory), or Possible (inferred from a software list alone).
    - It shows as a pill on the Register (with an Evidence filter and column), on a vulnerability's page (per source as well), and on asset and software Vulnerabilities tabs.
    - Possible ones are listed but count nowhere: not on the Overview, the Security Dashboard, compliance, snapshots, actions or workflows. They have no fix-by date.
    - The Overview says "N possible open". The first time Possible ones leave the figures, a note says so for 30 days, so the drop isn't read as fixes. Polaris knows all of this.

    Calls worth knowing
    - Inventory's per-asset open counts still include Possible ones.
    - A request to accept a Possible one still reaches the acceptors.
    - No feed today only lists software for vulnerabilities, so nothing reads Possible until a feed is marked that way or inference (COM-2676) lands.
    - No staging or production change is needed.
- id: 01MAEP72YYMGH0YMF7TGYTBHPY
  author: Steve Vine
  at: 2026-12-22T10:54:36.510163Z
  text: |-
    Pre-UAT pass, 22 Dec (staging d8ad002dc), E2E Test Company as E2E Admin A: Passed.

    Steps and what I saw:
    - Vulnerabilities ▸ Register ▸ Evidence filter offers Detected (63), Exact (807), Confirmed (46) and Possible (0).
    - Choosing Confirmed and the "Each one" view shows an Evidence column ("Confirmed" on VUL-1 and VUL-862, both Software flaw, source Security Feed).
    - VUL-1's page:
      - The Sources card has an Evidence column per sighting: "Lists software", "Confirmed".
      - The side panel's Evidence reads Confirmed.
    - VUL-938 (the endpoint baseline finding) reads "Checks machines · Detected" in its Sources card.

    Screenshots: ~/compass-uat/sprint-144/COM-2668/
assignee: steve
label:
- feature
priority: high
task_status: review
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