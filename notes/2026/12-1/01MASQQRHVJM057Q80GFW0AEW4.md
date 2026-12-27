---
id: 01MASQQRHVJM057Q80GFW0AEW4
created: 2026-12-26T17:52:50.235837Z
updated: 2026-12-27T10:41:11.371679Z
type: task
title: Pre-release versions (3.16.0a1, rc1, beta) sort before their release
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2732
sprint: shmmcvn
comments:
- id: 01MAVDBAJ896T752M7CKBEQN3C
  author: Steve Vine
  at: 2026-12-27T09:29:45.800845Z
  text: |-
    PR https://github.com/RootCause-IT/compass/pull/2721 merged to main (2f0bd9876), not yet on staging.
    Test releases (dev < alpha/a1 < beta/b2 < pre/preview/rc) now sort before their release, so "3.16.0a1 to before 3.16.0" can be read and a machine on 3.14.3 is Not affected. A lone letter (3.0.7a) and hotfixes (11.1.4-h7) still sort after, and words that aren't an order still read can't compare. Two Python benchmark cases added.
    Open: CVE-2026-18503 was stored as can't compare without its versions, so on production it will only be read again when its source next sends the advisory.
- id: 01MAVHDWTAF7SE0D62CKRE08SV
  author: Steve Vine
  at: 2026-12-27T10:41:04.330188Z
  text: "Pre-UAT on staging 70b96c2cc (deploy + Browser smoke green), E2E Test Company — **Passed**.\nThe software benchmark runs clean on staging: 204 cases, no breaks, including the two new test-release cases (3.16.0a1 / rc ordering) and the existing OpenSSL \"3.0.7a\" and hotfix \"-h7\" cases. \nCouldn't check on staging: a real advisory with a \"3.16.0a1 to before 3.16.0\" range — none in E2E. On production, CVE-2026-18503 is re-read only when its source next sends it (as noted on the PR)."
assignee: steve
label: null
priority: medium
task_status: review
---
**Found on production, 26 Dec 2026 (Moneypenny, batch 10).** Python advisory CVE-2026-18503 affects "3.16.0a1 to before 3.16.0". Compass reads that range as backwards ("the range starts at 3.16.0a1, after its end") and can't use it, so the advisory reads *can't compare* on all 26 machines with Python, though none runs a 3.16 test release.

**Cause.** Version comparison (`core/security_feed/versions.py`) puts any version with an extra trailing part after the shorter one. That's right for OpenSSL "3.0.7a" and PAN-OS "11.1.4-h7", but wrong for test releases, which come *before* their release: Python "3.16.0a1" / "b2" / "rc1", "2.0.0-beta.1", "1.4.0-alpha", "5.0-dev".

**What changes.** A version ending in a test-release marker sorts before the release it leads to:
- the words alpha, beta, rc, pre, preview, dev, with or without a number after them;
- a single **a** or **b** *followed by a number* (a1, b2). A letter on its own, such as OpenSSL "3.0.7a", stays after.
- Order among them: dev < alpha/a < beta/b < pre/preview/rc < the release.

Hotfix and service letters (h7, Ivanti R2, Cisco 17.9.4a) are unchanged. Anything else still reads *can't compare* rather than being guessed.

**Done when**
- "3.16.0a1 to before 3.16.0" is read, and a machine on 3.14.3 is Not affected.
- 3.16.0a1 < 3.16.0b1 < 3.16.0rc1 < 3.16.0, and 2.0.0-beta.1 < 2.0.0.
- 3.0.7a stays after 3.0.7, and 11.1.4-h7 stays between 11.1.4 and 11.1.5.
- The software benchmark still passes, with a case for test releases added.
- No migration and no API change: **independent**.