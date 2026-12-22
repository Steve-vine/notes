---
id: 01MAEZB2ENF4262QV45SKW7DEP
created: 2026-12-22T13:34:04.245937Z
updated: 2026-12-22T13:34:40.022821Z
type: task
title: 'Inferred-findings preview: Microsoft 365 Apps reads "2,323 to count" where 99 Confirmed was expected, and one line reads "0 Confirmed ones have no fix yet, so isn''t raised"'
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2693
sprint: shmmcvn
assignee: steve
label:
- bug
priority: medium
task_status: active
---
Found in the pre-UAT recheck on 22 Dec (staging 83a6c5677), E2E Test Company, on COM-2689's preview (Vulnerabilities ▸ Settings ▸ Raise inferred findings).

**What happens**
- **"Where it comes from" lists Microsoft 365 Apps with "2,323 to count".** COM-2689's investigation found 99 Confirmed for it on 23 devices, with about 1,700 more only Possible, which don't count. Either the number is right and the investigation was wrong, or the line counts Possible ones as "to count". People will read it as "these will be raised".
- **The second line has a grammar slip:** "0 Confirmed ones have no fix yet, so isn't raised".

**Done when**
- Each product's "to count" number is exactly the Confirmed findings that would be raised for it, and adds up to the total. Possible findings are shown separately, as "possible, not counted". If the investigation's 99 was wrong, say why in the comment.
- The line reads correctly for 0, 1 and many. For example, "None have no fix yet", "1 Confirmed finding has no fix yet, so it isn't raised", or "12 Confirmed findings have no fix yet, so they aren't raised".