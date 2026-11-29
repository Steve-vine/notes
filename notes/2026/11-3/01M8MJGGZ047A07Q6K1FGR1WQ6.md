---
id: 01M8MJGGZ047A07Q6K1FGR1WQ6
created: 2026-11-29T21:13:54.400879Z
updated: 2026-11-29T22:29:28.956852Z
type: task
title: Excluding a server closes its Misconfiguration vulnerability without saying the agent confirmed a fix
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2299
sprint: srsrrbg
comments:
- id: 01M8MPTWDDC32XBSWE1WV2C42E
  author: Steve Vine
  at: 2026-11-29T22:29:28.109837Z
  text: |-
    Built: PR #2310, merged to main (goes to staging with the next deploy).

    What people now see:
    - Excluding a server from a configuration check, built-in or custom, closes its open Misconfiguration vulnerability with one line on its timeline: "Closed: the server was excluded from CHB-22 by <person>: <reason>". The "Fixed — confirmed by Server agent: it no longer sees it." line no longer appears, since the agent still sees what fails.
    - The state stays Fixed: Compass has no separate closing state for this, and adding one would change the register's filters and figures. Its reason reads "Excluded: <reason>", as before, so it's plain it was excluded, not fixed.
    - Setting the check back to Checked while the server still fails reopens it as now ("Reopened: seen again by Server agent.").

    Not changed: the source line on the vulnerability still reads "No longer seen since …", which is the time the agent stopped reporting it as failing for this server.

    Tests: excluding a failing server closes its vulnerability with the exclusion line naming who and why, and no "Fixed" line, for a built-in check and for a custom one; removing the exclusion reopens it, still with no "Fixed" line. The misconfiguration, custom check, vulnerability and check engine tests and the whole unit suite pass.

    For Steve on staging: excluding a server from a failing check shows only the "Closed: the server was excluded…" line on the vulnerability's timeline. VUL-82 already has its two lines from the first exclusion; to see the new behaviour on it, set CHB-22 back to Checked for mpwxautomate (it reopens) and exclude it again.
assignee: steve
label:
- bug
priority: low
task_status: review
---
**Independent** (the vulnerability's timeline wording). Fix forward for COM-2280. Found in the pre-UAT pass on 29 Nov.

## What went wrong
I excluded CHB-22 (TLS 1.0 and 1.1 are off) for mpwxautomate with a reason. Its open vulnerability VUL-82 closed, state Fixed, with the reason "Excluded: Pre-UAT COM-2278: …". Good. But its timeline has two lines at the same moment:
- "Excluded: Pre-UAT COM-2278: …"
- "**Fixed — confirmed by Server agent: it no longer sees it.**"

The second isn't true: the server agent still sees TLS 1.0 and 1.1 on; a person excluded the server from the check. An auditor reading the vulnerability would take it as proof of a fix. The source line also reads "No longer seen since 29 Nov 2026, 20:57".

## After the fix
- Excluding a server closes its open vulnerability with only the exclusion on its timeline: "Closed: the server was excluded from CHB-22 by <person>: <reason>". No "confirmed by Server agent" line.
- If the state has to be Fixed, the reason and timeline say it was excluded, not fixed. (Or a closing state that says so, if one exists: decide.)
- Setting the check back to Checked reopens it as now ("Reopened: seen again by Server agent").

**Done when:** in CI, excluding a failing server closes its vulnerability with an exclusion line and no "confirmed by Server agent" line. On staging, excluding CHB-22 for mpwxautomate shows only the exclusion on VUL-82's timeline.

Screenshot: ~/compass-uat/133/COM-2280/vul82-closed-excluded.png