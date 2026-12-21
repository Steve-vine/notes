---
id: 01MACFCNASG2E62WM0MYQV9B2N
created: 2026-12-21T14:16:50.265515Z
updated: 2026-12-21T21:25:04.542124Z
type: task
title: '[3.3] When a source stops covering an asset its findings become "No longer assessed", never Fixed, and coverage expires after N days unseen'
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2669
sprint: shmmcvn
blocked_by:
- 01MACFD7N6SHRXD7ZV2YZFB6YB
comments:
- id: 01MACJXPBB1ARWYV88NPWBVD9S
  author: Steve Vine
  at: 2026-12-21T15:18:34.091393Z
  text: Track 2 (software and matching), once COM-2662 and COM-2663 from Track 1 are on main. Built by the Track 2 builder started 21 Dec.
assignee: steve
label:
- feature
priority: high
task_status: active
---
**Route stage 3: evidence and coverage.** Needs [3.1]. On the chain.

**Why**
Switching off Automox, or a laptop dropping out of it, must not close thousands of findings as fixed. And a source that hasn't seen a machine for months shouldn't count as checking it (MP-26215, 103 days unseen).

**Done when**
- A source switched off, removed, or no longer seeing an asset within the expiry (an Inventory ▸ Settings value, default 14 days) stops covering it.
- Its open findings there become **No longer assessed**: not open, not fixed, kept with their history. Inference picks those products up on its next pass, as Possible or Confirmed.
- If the source comes back and still reports a finding, it reopens as the same record; if it doesn't, the finding closes as "not seen since the source returned".
- A read that fails, or a refused permission, still closes nothing (today's rule).
- The Activity log says when and why coverage ended.