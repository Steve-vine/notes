---
id: 01M8XQFK2QAB51E4KPWF8DWWHF
created: 2026-12-03T10:33:56.567443Z
updated: 2026-12-03T16:32:53.82873Z
type: task
title: An Ubuntu 24.04 server's patch level names the security fixes it's missing, rather than "its release isn't covered by the distribution data" and judging by the last update alone
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2398
sprint: s5b5ggc
comments:
- id: 01M8XSY6PY51TDSNAE4CQHZ531
  author: Steve Vine
  at: 2026-12-03T11:16:52.573994Z
  text: |-
    Built: PR #2405, merged to main 3 Dec 11:16 (472f8e688). No migration.

    **For you now, in production (no release needed):** open Security Feed ▸ Sources ▸ Linux distributions (OSV.dev). Make sure it's switched on and press Read now. Ubuntu 24.04's fixes then fill within minutes, and datadogmonitor's patch level and CHB-24 are judged by them.

    Cause: not a matching bug. The server's "Ubuntu 24.04.5 LTS (Noble Numbat)" becomes release 24.04, the name OSV.dev uses for Ubuntu 24.04's fixes, so they match. 22.04, 20.04 and Debian 12 also match; all four were checked in code and against OSV.dev itself. The Linux distributions source only asks about packages that servers already report, so a release has no fixes until the source's first read after a server on it joins. datadogmonitor, the first Linux server in production, joined at 08:52. Production's logs show no read from OSV.dev in the two days up to about 11:05, so the source is either switched off or hadn't come round on its two-hour cycle. The read-only tools can't show which. Staging shows the matching works: it holds about 107,600 Ubuntu 24.04 fixes, and srv-rig-ubuntu is judged by 35 missing ones, which fail CHB-24.

    What you'll see after release:
    - When a server first reports packages on a release the Linux distributions source hasn't asked about, the source reads at the next ten-minute check (at most once in fifteen minutes) rather than waiting up to two hours. A newly joined Ubuntu server is judged by its missing fixes within about ten minutes.
    - Until then, the reason names the source and why, instead of "its release isn't covered by the distribution data":
      - "Ubuntu 24.04's security fixes come from the Security Feed's Linux distributions (OSV.dev) source, which hasn't read this server's packages yet" (adding the source's problem in brackets if its last read failed)
      - "… which is switched off"
      - "… which found none for this release"
    - The asset's Patch level card says this once, under the missing fixes: "Can't tell yet which security fixes it's missing, so it's judged by its last update: …". CHB-24 and Polaris use the same words.
    - Once read, the patch level lists each missing fix (package, installed and fixed version, USN, known-exploited flagged), and CHB-24 judges by them. That part already worked.
    - ADR 0188 §4 has a dated Amended block.

    Decision: "found none for this release" is still treated as "can't tell" (judged by last update), not "none missing". Otherwise a release OSV.dev didn't know would wrongly pass.

    Tested: new tests match a 24.04 server to its release's fixes (and 22.04, 20.04, Debian 12 names), plus the early read and the three reasons. The unit suite, PatchLevelCard and CI are all green. After deploy I'll check srv-rig-ubuntu on staging still reads "Missing N security fixes…".
- id: 01M8YC0VJ473Z1ACWT7V0E81VP
  author: Steve Vine
  at: 2026-12-03T16:32:53.828495Z
  text: |-
    Pre-UAT on staging (7aa8d8413, E2E Test Company): **Passed**

    Steps: Read now on srv-rig-ubuntu, then its details.

    Seen:
    - It's judged by fixes, not by last update.
    - Missing 35 security fixes: 3 critical, 12 high, 7 medium, 6 low and 7 not rated. 33 are past the company's days, and the oldest is 673 days old.
    - CHB-24 fails with "Missing 35 security fixes; 33 past the company's days, the oldest released 673 days ago (libxml2 2.9.14+dfsg-1.3ubuntu3.1); 2 with no release date from the distribution".
    - On the asset's Security tab, the Patch level box showed the same, with the worst 20 and "Show 15 more".

    Files: ~/compass-uat/sprint-136/COM-2398/srv-rig-ubuntu-patch-level.txt.
assignee: steve
label:
- bug
priority: medium
task_status: review
---
**Independent; may be configuration only.** Found 3 Dec on production with the first Linux server, datadogmonitor (AST-176, Ubuntu 24.04.5 LTS "Noble Numbat").

## What happens now
- Its patch level reads **"judged by last update: its release isn't covered by the distribution data"**, and its security fixes are "not covered".
- So CHB-24 (security fixes within the company's days) passes only because something was installed today. Compass can't say which Ubuntu security fixes (USNs) are missing, as it does for Windows servers.
- Compass judges a Linux server exactly only when the Security Feed's **Linux distributions** source holds fixes for its release. Production holds none for Ubuntu 24.04.

## What Steve wants
- Find out why production has no Ubuntu 24.04 fixes. Is the Linux distributions source switched on in production, and does it read Ubuntu? Does it skip 24.04 (noble) or name it differently from how the server's release is matched? Do the same check for 22.04 and 20.04, and for Debian 12.
- Whatever the cause, an Ubuntu 24.04 server's patch level then **names the missing security fixes** (package, fixed version, USN), with known-exploited ones flagged. CHB-24 judges by them, as it does for Windows and the Red Hat family.
- If a release really has no data, say which source would supply it, rather than only "isn't covered".
- If the fix is turning a source on or changing its settings in production, say so on the task. Steve does that on screen, and no code is needed.

## Done when
- datadogmonitor's patch level, after its next read, lists the security fixes it lacks (or "none missing") from Ubuntu's own data, and CHB-24 is judged by them.
- The same works on a staging Ubuntu 24.04 server.
- A test covers matching a 24.04 server to its release's fixes.