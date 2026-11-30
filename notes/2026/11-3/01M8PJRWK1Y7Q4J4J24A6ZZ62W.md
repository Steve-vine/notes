---
id: 01M8PJRWK1Y7Q4J4J24A6ZZ62W
created: 2026-11-30T15:56:57.313773Z
updated: 2026-11-30T15:57:21.032926Z
type: task
title: 'Grouped Vulnerabilities: clicking the title of a one-vulnerability issue opens it (today the title still only expands)'
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2322
sprint: srsrrbg
assignee: steve
label:
- bug
priority: medium
task_status: active
---
**Independent** (screen only). Fix forward for COM-2313, found in the pre-UAT pass on 30 Nov (staging 10369550b).

## What's wrong
In Vulnerabilities ▸ Register with Group by issue on, an issue with only one vulnerability (e.g. "E2E UAT4 Polaris company-wide - no MFA on the VPN", VUL-17):
- **Clicking its title** expands and collapses it, just as before COM-2313. That's the thing people click.
- **Clicking elsewhere** on the row (severity, counts) opens VUL-17, as COM-2313 meant.
- **Why:** the title is itself the expand button, so it swallows the click.

Lines inside a several-server group work: clicking srv-rig-ubuntu's line in the CHB-17 group opened VUL-85.

## After the fix
- **One-vulnerability issue:** clicking its **title** opens the vulnerability, like the rest of the row. Only the caret (▸) expands it, with its own label "Show where" for the keyboard and screen readers.
- **Several-server issue:** clicking the title still expands it (unchanged).
- **Keyboard:** Tab reaches the title, which is a link to the vulnerability for one-vulnerability issues. Enter opens it, and the caret is a separate button.

**Done when:**
- In CI, clicking the title of a one-vulnerability group navigates to it, and clicking the caret expands without navigating.
- On staging, clicking "E2E UAT4 Polaris company-wide - no MFA on the VPN" opens VUL-17.