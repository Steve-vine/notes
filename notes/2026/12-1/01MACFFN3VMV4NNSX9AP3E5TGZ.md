---
id: 01MACFFN3VMV4NNSX9AP3E5TGZ
created: 2026-12-21T14:18:28.347344Z
updated: 2026-12-22T00:31:23.2845Z
type: task
title: '[6.1] Workstation vulnerabilities go live: Automox''s missing updates on every device come into the register as Detected'
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2679
sprint: shmmcvn
blocked_by:
- 01MACFBDW2BT6CN0J7SHQPCJXH
- 01MACFD7N6SHRXD7ZV2YZFB6YB
- 01MACFCHYCVF5F8QXGTVZCDT18
- 01MACFCNASG2E62WM0MYQV9B2N
comments:
- id: 01MACJY3H39WM74ASRC6ZQ720J
  author: Steve Vine
  at: 2026-12-21T15:18:47.58721Z
  text: 'End of route (stages 5–7): one session, started once both tracks are finished. Not yet assigned.'
assignee: steve
label:
- feature
priority: high
task_status: active
---
**Route stage 6: device vulnerabilities live.** Needs [2.1], [3.1], [3.2] and [3.3]. Mostly settings: a feed, no service-specific code.

**Done when**
- An Automox vulnerabilities feed reads every device group (not only servers): missing updates with their CVEs, severity and fixing update, raised on each device as **Detected**. Ignored-in-Automox comes in as Accepted, as for servers today.
- Its coverage is declared ([3.1]), so inference steps back for every app Automox covers on that device and fills only the rest.
- The first run is previewed, and Steve agrees the counts and the explanation of the jump in figures before it applies on production.
- Inferred known-exploited CVEs on endpoints with nothing covering them are raised as Confirmed or Possible ([5.1]), most urgent first.
- When a workstation tool is added later (for example, Microsoft Defender Vulnerability Management), it's one more feed, and its findings join the same records as further sightings.