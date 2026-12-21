---
id: 01MACFGDKCB9TTT0MNS6FBMCH2
created: 2026-12-21T14:18:53.420613Z
updated: 2026-12-21T15:18:55.72831Z
type: task
title: '[7.1] Retire what the new model replaces: the Discovered ▸ Software queue, software rules, Unmatched as a work queue and manual device links'
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2682
sprint: shmmcvn
blocked_by:
- 01MACFBJSS8F0VMQQJHBQCJQ16
- 01MACFBQHJC28K6XDWA90AA42W
- 01MACFEBFHMSVTEYD77YYBR2YY
- 01MACFENVBMG9829XP3X3F7ZKE
- 01MACFFN3VMV4NNSX9AP3E5TGZ
comments:
- id: 01MACJYBFGS3N235WNCYZ7RRJZ
  author: Steve Vine
  at: 2026-12-21T15:18:55.728142Z
  text: 'End of route (stages 5–7): one session, started once both tracks are finished. Not yet assigned.'
assignee: steve
label:
- chore
priority: low
task_status: todo
---
**Route stage 7: retire.** Needs [2.2], [2.3], [4.4], [5.1] and [6.1], all live on production and checked by Steve.

**Done when**
- The screens, Polaris tools and API routes the new model replaces are removed, with old links redirecting to their replacement:
  - Discovered ▸ Software as a decision queue, replaced by product mapping ([4.1]);
  - Software rules, replaced by the map and catalogue rules ([4.3]);
  - the manual technology asset ↔ Entra device link, replaced by automatic joins ([2.2]);
  - Unmatched as the main home for scanner targets, replaced by rules ([2.3]); it stays for genuinely unidentified targets;
  - the Software entry's separate Advisories judgement, now one with the register ([5.1]).
- The briefs (information architecture, data model) and the Polaris instructions describe the new model.
- The change log tells people what moved and where.