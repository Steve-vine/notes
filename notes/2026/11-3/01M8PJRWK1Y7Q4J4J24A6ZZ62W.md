---
id: 01M8PJRWK1Y7Q4J4J24A6ZZ62W
created: 2026-11-30T15:56:57.313773Z
updated: 2026-11-30T16:56:30.919877Z
type: task
title: 'Grouped Vulnerabilities: clicking the title of a one-vulnerability issue opens it (today the title still only expands)'
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2322
sprint: srsrrbg
comments:
- id: 01M8PKTDHQVXQF6EEE8A7PB2E4
  author: Steve Vine
  at: 2026-11-30T16:15:16.023341Z
  text: |-
    Built: PR #2325, merged to main as 92b96ebaa (goes to staging with the next deploy).

    What people see in Vulnerabilities ▸ Register with Group by issue on:
    - An issue with one vulnerability: its title is now a link to the vulnerability. Clicking it (or Tab to it and Enter) opens it, as the rest of the row already did. Only the caret (▸) opens the issue in place. The caret is its own button, read out as "Show where <title> is".
    - An issue on several servers: unchanged. Clicking its title still opens it in place.
    - Also unchanged: the selection box, the "Open VUL-n ›" link under the title, and the bulk actions.

    What to check on staging: click "E2E UAT4 Polaris company-wide - no MFA on the VPN" and you should land on VUL-17. Back on the Register, click its caret and the issue opens in place without leaving the page. Click the CHB-17 group's title and it still opens in place.
- id: 01M8PP5YE784KJ7WFRBSRH9DRJ
  author: Steve Vine
  at: 2026-11-30T16:56:30.919685Z
  text: |-
    **Pre-UAT: Passed** (staging 641925079, 30 Nov ~16:56, E2E Admin A, E2E Test Company)

    **Steps:** Vulnerabilities ▸ Register with Group by issue on.

    **Seen:**
    - **Title opens it:** "System drive isn't encrypted (CHB-13)" is on one server. Clicking its **title** opened **VUL-81** straight away.
    - **Caret expands it:** back on the Register, clicking its caret ("Show where … is") opened the issue in place without leaving the page. It showed mpwxautomate's line with "Open VUL-81 ›" and "Asset ›".
    - **Several-server issues:** the CHB-17 issue (2 servers) has no caret and still opens in place from its title.

    **What to look at:** click any one-server issue's title on the grouped Register.
assignee: steve
label:
- bug
priority: medium
task_status: review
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