---
id: 01MAERGG3Q4ZEG3RD4R1K68DVR
created: 2026-12-22T11:34:42.039861Z
updated: 2026-12-22T13:32:24.979315Z
type: task
title: 'Vulnerabilities Register: the On filter''s Servers, Cloud accounts, Images and Repositories always read (0)'
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2690
sprint: shmmcvn
comments:
- id: 01MAETY25FWG4XR3BY3C8CGRN6
  author: Steve Vine
  at: 2026-12-22T12:17:03.662987Z
  text: |-
    Merged: PR #2678 (32ac4937d). No migration.

    What changed: on Vulnerabilities ▸ Register, the On filter's Servers, Cloud accounts, Images and Repositories choices now show how many of the listed vulnerabilities are on technology assets of that kind, with the other filters applied, the same way Endpoints and Systems and company-wide already did. They no longer always read (0).

    Servers is still counted inside "Systems and company-wide" as well, by design. That choice means everything not on an endpoint, and Servers is one kind within it.

    Not on staging yet.
- id: 01MAEZ81GKB7K9QCZ0W1CJJEHZ
  author: Steve Vine
  at: 2026-12-22T13:32:24.979115Z
  text: |-
    Pre-UAT recheck, 22 Dec (staging 83a6c5677), E2E Test Company as E2E Admin A: Passed.

    Steps and what I saw on Vulnerabilities ▸ Register:
    - No other filters: the On filter reads Endpoints (0), Systems and company-wide (897), Servers (892), Cloud accounts (0), Images (0), Repositories (0). Servers no longer reads (0).
    - Choosing Servers: "892 of 897 open vulnerabilities match, in 872 issues", the same as its count.
    - With Severity Critical: the list reads "79 of 897 open vulnerabilities match", and the On filter follows it: Systems and company-wide (79), Servers (79), the others (0).
    - Cloud accounts, Images and Repositories read (0), as E2E has none (the coverage card says "none recorded" for each).

    Screenshots: ~/compass-uat/sprint-144/COM-2690/
assignee: steve
label:
- bug
priority: medium
task_status: review
---
Found by the pre-UAT pass on 22 Dec (staging d8ad002dc), E2E Test Company; judged by the fix-forward builder.

**What happens**
On Vulnerabilities ▸ Register, the On filter offers Endpoints, Systems and company-wide, Servers, Cloud accounts, Images and Repositories. Servers reads (0) even though servers have open findings; choosing it lists them.

**What's intended, and what isn't**
- Servers are counted under "Systems and company-wide" as well: that's intended. That choice is everything not on an endpoint, and Servers is one kind of technology asset within it (COM-2670 added the kinds so the coverage card's links can open the Register on them).
- The (0) is wrong: the Register only counts its first two choices, so every kind reads (0) whatever is on it.

**Done when**
- Each of Servers, Cloud accounts, Images and Repositories shows how many of the listed vulnerabilities are on technology assets of that kind, with the other filters applied, as the first two do.