---
id: 01MACFEXB2JAN2SFKF72MA5JBE
created: 2026-12-21T14:18:04.002321Z
updated: 2026-12-21T23:38:50.840884Z
type: task
title: '[5.2] Software on a release line with no fix coming reads "Out of support, no fix", not Not patched forever'
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2677
sprint: shmmcvn
blocked_by:
- 01MACFDTR1AGW4HSBA22JXH9HD
- 01MACFE33D8CXC4BM9V395DJN2
comments:
- id: 01MACJXXTEHXR5FB84CCMDQH85
  author: Steve Vine
  at: 2026-12-21T15:18:41.742297Z
  text: 'End of route (stages 5–7): one session, started once both tracks are finished. Not yet assigned.'
assignee: steve
label:
- feature
priority: medium
task_status: active
---
**Route stage 5: inference rebuilt.** Needs [4.2] and [4.3].

**Why**
CVE-2026-96957 marks all 260 .NET 9 devices affected, because .NET 9 is out of support and no 9.x fix will come. Patch tools see nothing to install, so it looks fine there, and inference shows it as unpatched indefinitely. Neither tells the real story: the fix is to move to a supported release.

**Done when**
- Where an affected release line is out of support (from the catalogue's support dates per line) and the advisory has no fix for it, the finding reads **Out of support, no fix**. Its remedy is "upgrade to a supported release (…)", and it has its own fix-by target in the company's settings.
- One such finding per asset and product, listing the CVEs, rather than one per CVE.
- It's counted and filtered on its own on the Overview and the Security Dashboard.
- Detecting sources that report nothing for an out-of-support product don't hide it: support comes from the catalogue, not from the patch tool.