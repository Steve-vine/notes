---
id: 01MAFQW4YCVCRCE5NR605N1RZX
created: 2026-12-22T20:42:49.676024Z
updated: 2026-12-23T08:43:12.874151Z
type: task
title: The "Raise inferred findings" preview times out on a real-sized company (about 7 minutes, then "Couldn't work out what it would raise") and leaves the API answering errors to other pages
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2696
sprint: shmmcvn
assignee: steve
label:
- bug
priority: high
task_status: active
---
Found switching sprint 144 on in staging's **Test Company** (production's feeds; 1,263 devices) on 22 Dec, staging ee8cc745f.

**What happens**
- Vulnerabilities ▸ Settings ▸ switch "Raise inferred findings" on (not saved). The preview spins for about 7 minutes, then reads "Couldn't work out what it would raise".
- Straight after, other pages on staging briefly answered errors. The preview's request appears to tie up the API.
- In E2E Test Company (33 machines) the same preview answers in seconds. Production is Test Company's size, so this would happen there. Until it's fixed, nobody can see what switching inference on would do, and the release's main decision can't be made.

**Done when**
- On Test Company the preview answers within about 30 seconds, or works in the background with progress and the result kept, never holding an API process for minutes.
- A preview that can't finish says so plainly and doesn't affect other pages.
- Its figures are the same as before (COM-2689 and COM-2693's breakdown, adding up).
- Tested at Test Company's size (about 1,300 devices, their installed software and the full Security Feed), with the time recorded in the PR.