---
id: 01MAERGG3Q4ZEG3RD4R1K68DVR
created: 2026-12-22T11:34:42.039861Z
updated: 2026-12-22T11:35:40.315549Z
type: task
title: 'Vulnerabilities Register: the On filter''s Servers, Cloud accounts, Images and Repositories always read (0)'
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2690
sprint: shmmcvn
assignee: steve
label:
- bug
priority: medium
task_status: active
---
Found by the pre-UAT pass on 22 Dec (staging d8ad002dc), E2E Test Company; judged by the fix-forward builder.

**What happens**
On Vulnerabilities ▸ Register, the On filter offers Endpoints, Systems and company-wide, Servers, Cloud accounts, Images and Repositories. Servers reads (0) even though servers have open findings; choosing it lists them.

**What's intended, and what isn't**
- Servers are counted under "Systems and company-wide" as well: that's intended. That choice is everything not on an endpoint, and Servers is one kind of technology asset within it (COM-2670 added the kinds so the coverage card's links can open the Register on them).
- The (0) is wrong: the Register only counts its first two choices, so every kind reads (0) whatever is on it.

**Done when**
- Each of Servers, Cloud accounts, Images and Repositories shows how many of the listed vulnerabilities are on technology assets of that kind, with the other filters applied, as the first two do.