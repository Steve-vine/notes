---
id: 01M8Y063ENRPDANMWZ7XT5GCRZ
created: 2026-12-03T13:06:02.837565Z
updated: 2026-12-03T16:33:11.727168Z
type: task
title: A Version match vulnerability raised from a package that's no longer judged (a fallback or old kernel, a leftover or removed package) closes saying why, not "Fixed, confirmed by Version match"
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2405
sprint: s5b5ggc
comments:
- id: 01M8Y1RYT0P72JA3N14R105C1A
  author: Steve Vine
  at: 2026-12-03T13:33:49.24817Z
  text: |-
    Built: PR #2412, merged to main 3 Dec 13:33 (35a573e37). No migration.

    What you'll see:
    - At a server's next Version match run, a vulnerability raised from a package Compass no longer judges closes with the reason, as Compass's:
      - "Closed: kernel 6.8.0-149 is a fallback the server isn't running"
      - "Closed: kernel 5.4.0-42 is an old kernel, no longer judged"
      - "Closed: python3.10 3.10.12-1~22.04.5 is left over from an earlier release (Ubuntu 22.04)"
      - "Closed: openssl is no longer installed" (removed, or only its settings left)
    - The Fix card shows that reason under the state, and the same line is added as a Compass comment.
    - These closures don't count in the Overview's fixed figure or average days to fix.
    - If the package is judged again and still lacks the fix (the fallback becomes the running kernel, or the package is reinstalled), the same VUL reopens.
    - "Fixed, confirmed by Version match" is kept for a real fix: the read shows the fixed version, or another version of the package in its place.
    - A person's Accepted or False positive stands. Nothing is raised for a package that isn't judged.
    - The 14 already raised on datadogmonitor close with the fallback reason using what they already hold; no data change is needed.

    **For you to check — the state used:** these close as **False positive** with Compass's reason, rather than a new state. False positive is the only closed state that isn't a fix, keeps them on the register, and needs no migration. Each was raised wrongly against a package Compass shouldn't have judged. Only Compass's own (no person set it, and the reason starts "Closed: ") ever reopens; a person's False positive never does. This amends ADR 0129 §4, where only a person set False positive. ADR 0188 §6 has a dated Amended block. Say if you'd prefer a separate state.

    Also:
    - Several reasons on one vulnerability are joined (up to three, then "and N more like them").
    - "No longer installed" is used only when none of the package remains.
    - A vulnerability a person marked fixed early stays Fixed.

    Tested: unit tests for each reason, a real fix, and a mix. Integration tests: the fallback closes with its reason, adds 0 to the fixed figure, raises nothing new, and reopens when it becomes the running kernel, while a person's Accepted and False positive stand; an old kernel closes with its reason; an rc package closes, reopens when reinstalled, then a real fix closes it as Fixed and counts. CI was green.

    To check: in production after release, datadogmonitor's 14 (VUL-845 onwards) close with the fallback reason and the Overview's fixed count doesn't rise by 14.
- id: 01M8YC1D1FQ7BBCB699WNX37CR
  author: Steve Vine
  at: 2026-12-03T16:33:11.726974Z
  text: |-
    Pre-UAT on staging (7aa8d8413, E2E Test Company): **Passed** for a real fix and reopening; **Couldn't check** the "Closed: …" path

    Steps:
    1. 16:11: installed libxml2's fix on srv-rig-ubuntu (held-package up), then Read now. Version match ran at 16:20.
    2. 16:21: held it back again (held-package down), then Read now. Version match ran at 16:31.

    Seen:
    - After the fix, all 25 libxml2 Version match vulnerabilities went to Fixed. VUL-35's history reads "Fixed, confirmed by Version match: it no longer sees it."
    - The Overview's fixed figure went from 0 to 25, and open from 120 to 94. The server's missing fixes went from 35 to 9.
    - After holding it back, the same 25 VUL numbers reopened ("Reopened: seen again by Version match"), keeping their first-seen and fix-by dates, and missing fixes went back to 35.
    - After a Read now, a vulnerability changes about 10 minutes later: up to 5 minutes for the next check-in, then a 5-minute wait before Version match runs.

    Couldn't check: closing as False positive with "Closed: …". The test servers have no fallback or old kernels and no removed packages, and nothing on staging has such a reason.

    For you to look at in production after release: datadogmonitor's 14 (VUL-845 onwards) close with "Closed: kernel 6.8.0-149 is a fallback the server isn't running", and the Overview's fixed count doesn't rise by 14.

    Files: ~/compass-uat/sprint-136/COM-2405/ (02-held-package-up-fixed.txt, 03-held-package-down-reopened.txt, figures-before.txt, held-package-log.txt).
assignee: steve
label:
- bug
priority: medium
task_status: review
---
**Fix-forward for COM-2403** (merged, PR #2410). Independent. Found 3 Dec on production with datadogmonitor (AST-176).

## What happens now
- After the clean-up, Version match raised **14 vulnerabilities on datadogmonitor** (VUL-845 onwards, "The linux 6.8.0 package has a known flaw"). They're kernel 6.8.0-151's fixes judged against the **6.8.0-149 fallback** kernel, which the server isn't running.
- COM-2403 stops judging the fallback, old kernels, leftover packages from an earlier release and removed (`rc`) packages. Its builder notes that vulnerabilities raised from them **close at the server's next read**.
- They would close as **"Fixed, confirmed by Version match"**. That claims a fix was installed when nothing changed on the server; Compass simply stopped (wrongly) counting them.

## What Steve wants
- A Version match vulnerability whose package is **no longer judged** closes with the reason, as Compass's:
  - "Closed: kernel 6.8.0-149 is a fallback the server isn't running";
  - "Closed: an old kernel, no longer judged";
  - "Closed: left over from an earlier release";
  - "Closed: the package is no longer installed".
  - Not Fixed, and not counted in the Overview's fixed figures or average days to fix.
- **Fixed, confirmed by Version match** stays for the real case: a read shows the fixed version installed.
- A person's Accepted or False positive stands. Nothing new is raised for a package that isn't judged.
- If that package is judged again later (for example the fallback becomes the running kernel), it reopens as today.

## Done when
- On production after release, datadogmonitor's 14 close with "Closed: kernel 6.8.0-149 is a fallback the server isn't running", and the Overview's fixed count doesn't rise by 14.
- A test covers each reason, and a real fix still closing as Fixed.