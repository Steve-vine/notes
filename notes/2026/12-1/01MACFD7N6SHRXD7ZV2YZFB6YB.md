---
id: 01MACFD7N6SHRXD7ZV2YZFB6YB
created: 2026-12-21T14:17:09.03086Z
updated: 2026-12-21T19:35:41.448623Z
type: task
title: '[3.1] A feed says what kind of evidence it gives and what it covered on each machine, as settings'
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2671
sprint: shmmcvn
blocked_by:
- 01MACFAJBEV8FP9054MA8JM8SF
comments:
- id: 01MACJXM38MAEPA336211MV4SF
  author: Steve Vine
  at: 2026-12-21T15:18:31.78455Z
  text: Track 2 (software and matching), once COM-2662 and COM-2663 from Track 1 are on main. Built by the Track 2 builder started 21 Dec.
assignee: steve
label:
- feature
priority: high
task_status: active
---
**Route stage 3: evidence and coverage.** Needs ADR [0.2]. On the chain.

**Why**
Compass can't tell whether a detecting source has nothing to report about Chrome on a laptop because Chrome is up to date, or because it never looks at Chrome. Without that, inference can't step back where a real check exists.

**Done when**
- A Collection feed (and each built-in source: AWS, Azure, Nessus, Version match) declares its evidence as a setting: **checks machines** or **lists software**.
- A detecting feed can map **what it covered** on each machine from the service's own data. For example, the packages Automox lists on a device, installed or not, or the software Defender assessed. This is a general capability of the Collection language (ADR 0148), with no code that knows a service; the ADR 0147 §9 test still passes.
- For any asset and product, Compass can say which detecting sources covered it and when they last read it.
- The Automox Devices feed is set up this way on staging, as the first example.