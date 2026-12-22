---
id: 01MACFG6311P93JMHDC52DJ9PA
created: 2026-12-21T14:18:45.729405Z
updated: 2026-12-22T01:00:00.915912Z
type: task
title: '[6.3] Configuration baselines per kind of asset: a machine that falls short (not encrypted, no EDR, unsupported OS) is a finding in the register'
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2681
sprint: shmmcvn
blocked_by:
- 01MACFBDW2BT6CN0J7SHQPCJXH
- 01MACFBVSDFDEJT3Q5VNJ05S6X
comments:
- id: 01MACJY896YZ4K9D1EXSTSGM39
  author: Steve Vine
  at: 2026-12-21T15:18:52.454614Z
  text: 'End of route (stages 5–7): one session, started once both tracks are finished. Not yet assigned.'
assignee: steve
label:
- feature
priority: low
task_status: active
---
**Route stage 6.** Needs [2.1] and [2.4]. Optional: the last piece of the "configuration" goal.

**Why**
Devices already have fleet checks (managed, compliant, encrypted, protected, patched), and servers have Compass checks (CHB-) from the agent. They live apart from the register, so a laptop with no EDR isn't tracked to a fix the way a vulnerability is.

**Done when**
- Each kind of asset has a baseline of desired settings, set per company. For example:
  - Endpoint: encrypted, managed, compliant, EDR protected, supported OS, automatic updates.
  - Server: agent reporting, backed up, patched within targets, supported OS.
- A machine that falls short gets a **Misconfiguration** finding with an owner and fix-by. It closes when the source says the setting is met, and turns Stale when the source goes stale ([1.1]).
- The existing fleet checks and Compass checks feed the baselines; nothing is lost from those screens.
- Aikido, AWS and Azure misconfigurations sit alongside them, as today.