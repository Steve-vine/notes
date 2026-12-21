---
id: 01MACFFX3RGPVE4RWEDZGY362E
created: 2026-12-21T14:18:36.536092Z
updated: 2026-12-21T22:58:20.629032Z
type: task
title: '[6.2] The register reads by fix ("Update Edge on 40 machines") and groups endpoint findings, stored per machine but shown as one line'
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2680
sprint: shmmcvn
blocked_by:
- 01MACFBDW2BT6CN0J7SHQPCJXH
comments:
- id: 01MACJY5B448PAQD4940TM0JV0
  author: Steve Vine
  at: 2026-12-21T15:18:49.444524Z
  text: 'End of route (stages 5–7): one session, started once both tracks are finished. Not yet assigned.'
assignee: steve
label:
- feature
priority: high
task_status: active
---
**Route stage 6: device vulnerabilities live.** Needs [2.1]. Should land with or before [6.1], so the jump in endpoint records arrives in a readable shape.

**Why**
Per-device records multiply: one CVE on 165 laptops is 165 records. People work by fix, not by CVE: one Edge update closes hundreds of CVEs on every machine it reaches.

**Done when**
- A **By fix** view lists each fix (an update, a KB, or a version to move to), with the machines that need it, the CVEs it closes, its worst severity, the earliest fix-by and the owner(s). For example: "Update .NET 8 to 8.0.33 on 161 devices" or "Install KB5143584 on 7 servers". It opens the machines behind it.
- On endpoints, the Register groups by issue by default ("CVE-2026-111497 on 165 devices"), with one owner and fix-by per group where the rules give one. Each machine's record is still kept, so it closes accurately per machine.
- Bulk actions (accept, assign, raise a risk) work on a fix or a group.
- Polaris can answer "what are the five fixes that would close the most critical findings?".