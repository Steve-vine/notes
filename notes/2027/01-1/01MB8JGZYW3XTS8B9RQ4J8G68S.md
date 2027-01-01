---
id: 01MB8JGZYW3XTS8B9RQ4J8G68S
created: 2027-01-01T12:10:22.044551Z
updated: 2027-01-01T20:04:34.208502Z
type: task
title: 'Technology assets: sources and "Not checked" say what is true (no "checked exactly" on unchecked servers, the right reason, the right source credited)'
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2823
sprint: svc4rgm
comments:
- id: 01MB98DCJNVDRF68AYH4EPAGGG
  author: Steve Vine
  at: 2027-01-01T18:32:52.565479Z
  text: |-
    Merged to main (#2796). Not on staging yet.

    What changed on technology assets:
    1. "OS checked exactly" is said only of a server whose missing patches were really worked out.
    2. A server Compass could judge but holds no software list for says "Its software list hasn't been read", and says so when it is switched off.
    3. Where the server agent reports for a server, its software, patches and settings are credited to Server agent, with the agent's own date.
    4. Apps inferred counts a program once, however many of the asset's machines run it.
    5. A repository or image that a feed read through and found nothing on stays current.
    6. Operating system not known no longer lists clusters whose node pools name theirs.
    7. Polaris says Not assessed for an asset with nothing open that nothing checks, instead of None open.

    Two existing tests still expected "None open" and were updated to match point 7.
- id: 01MB9DN9905KNEWX347M1274GE
  author: Steve Vine
  at: 2027-01-01T20:04:34.208282Z
  text: 'Pre-UAT on staging (E2E Test Company, 1 Jan): Passed on AST-69: the server agent is credited, and the operating system reads checked exactly because it was. Couldn''t check a switched-off server or one whose software was never read; look at one on production.'
assignee: steve
label:
- bug
priority: medium
task_status: review
---
**Found in the Inventory review, 1 Jan 2027 (production, v0.73.0).** Independent.

## What's wrong
1. **"OS checked exactly (Version match)" beside "Missing patches: Not checked"** on AST-179, AST-243 and AST-244. Any stored judgement counts, including "not judged". The asset then also counts as having a detecting source.
2. **Wrong reason.** AST-243 and AST-244 run Ubuntu 24.04, which Compass reads, but say "Compass doesn't read security fixes for this operating system". The truth is that no package list is held for them: they are switched off.
3. **Wrong source credited.** AST-27, AST-169 and AST-170 show Software and Patches under Active Directory. The server agent provides them. If an agent stopped, the directory's daily read would keep them reading Current.
4. **"8220 apps inferred" on AST-179** adds up 12 machines that run mostly the same software.
5. **Repositories with nothing open go Stale** (AST-395, AST-416): last seen moves only when a finding is reported, not when the source reads the repository and finds nothing.
6. **"Operating system not known"** counts AST-245, whose Software tab lists Ubuntu 22.04 (SFT-24). Node pools are left out of the check.
7. **Polaris says "None open"** for a server nothing has ever assessed (AST-42). ADR 0203 §13: it reads Not assessed.

## Cause
- 1, 3, 4: `core/asset_sources.py` `of_containers`.
- 2: `core/server_agent/missing_fixes.py` returns NOT_JUDGED when no package list is held; `not_checked.py` words that as an unsupported system.
- 5: the pill uses `target.last_seen_at`.
- 6: `core/inventory_os.py` `reported` filters on an empty `part`.
- 7: `assistant/tools/inventory_technology.py` `_vulnerabilities`.

## Done when
- Each asset above reads correctly on production data, and each has a test.
- The reason says "its software list hasn't been read", and says so if the machine is switched off.