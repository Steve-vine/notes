---
id: 01M8XWQCZTSM7D69C8SP4SEZ54
created: 2026-12-03T12:05:35.354369Z
updated: 2026-12-03T16:32:57.392197Z
type: task
title: 'A Linux server''s patch level counts real missing fixes: the kernel is judged by the one it runs (plus "reboot to finish" when a newer one is installed), old kernels left behind are a note not 112,839 missing fixes, and only installed packages count'
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2403
sprint: s5b5ggc
comments:
- id: 01M8XXTA2NSV98TWEK4S48N3QZ
  author: Steve Vine
  at: 2026-12-03T12:24:39.25341Z
  text: |-
    From Testing, 3 Dec ~12:30. Steve rebooted datadogmonitor and ran `apt autoremove --purge` plus a purge of the `rc` packages. dpkg-query now shows only 6.8.0-151 (newest) and 6.8.0-149, all `ii`. Every 5.4, 5.15 and older 6.8.0 kernel is gone.

    Ubuntu always keeps one previous kernel as a fallback: autoremove keeps the newest two. So:
    - The usual case is the running kernel plus one fallback. The fallback is NOT judged for missing fixes. It can be mentioned quietly ("6.8.0-149 kept as a fallback") but never as something to remove.
    - The "old kernels still installed: remove them" note is for MORE than one kernel older than the running one, or any kernel from an earlier release.
    - Test that one fallback kernel gives no missing fixes and no removal note.

    The server is now the normal shape, so after the next read it's a good check that today's code still counts 149's misses. COM-2403 should make that go away.
- id: 01M8XZW550FQ8W53TV2D5A9YCY
  author: Steve Vine
  at: 2026-12-03T13:00:36.896343Z
  text: |-
    Built: PR #2410, merged to main 3 Dec 12:59 (df9af18d5). No migration. Includes your 3 Dec addition about the fallback kernel.

    What you'll see:
    - **Only installed packages count.** The agent now reads each Debian/Ubuntu package's status. A package removed with only its settings left ("rc") isn't judged, and isn't suggested in Discovered ▸ Software.
    - **The kernel is judged by the one the server runs.** The agent reads the running kernel, and the Patch level card shows it as Kernel (e.g. 6.8.0-149-generic).
    - **Reboot to finish:** a newer kernel installed but not running shows "Reboot to finish: kernel 6.8.0-151 is installed but 6.8.0-149 is running." Its fixes still count as missing until the reboot. CHB-24 adds the same line.
    - **Old kernels are never missing fixes.** One older kernel from the current release is the normal fallback: it's mentioned quietly ("Kernel 6.8.0-149 is kept as a fallback"), never judged, and never something to remove. More than one older kernel, or any from an earlier release, shows "76 old kernels are still installed (oldest 5.4.0-42, from Ubuntu 20.04): remove them with apt autoremove --purge" (dnf remove --oldinstallonly on the Red Hat family).
    - **Packages left over from an earlier release** (version marked for an older Ubuntu, Debian or Red Hat release) are listed in a fold-out, "Left over from an earlier release (N)", and not judged against the current release's fixes.
    - **Each missing fix counts once,** however many packages lack it. A kernel fix missing from two kernel packages is one row, "linux, linux-signed". The patch level, CHB-24 and the missing-fixes list all count this way.
    - **"Released N days ago" uses the distribution's own notice** (USN, DSA, RHSA). Where none is held, the fix reads "release date not known"; the patch level says how many, and those don't count as late. The CVE's date is never used instead.
    - Polaris's patch-level answer gives the same: count, undated fixes, running kernel, reboot line, notes and leftovers.
    - The same rules apply to Debian and to the Red Hat family's side-by-side kernels.

    Decisions:
    - "One per advisory" is counted as one per CVE on the server, not one per USN. Grouping by USN would have folded srv-rig-ubuntu's 35 into about a dozen.
    - When a server doesn't say which kernel it runs (an answer from before this release, or a cloud's package list), the newest installed kernel is judged.
    - Leftovers are caught only when the version carries a release mark. An unmarked package from an older release is still judged as current.
    - "From Ubuntu 20.04" comes from a small table of each release's kernel series. An unlisted series (for example an HWE kernel) just omits it.
    - Version match vulnerabilities raised from old kernels' packages close at the server's next read.
    - ADR 0188 §4 has a dated Amended block.

    srv-rig-ubuntu on staging, worked out against staging's data: still 35 missing, Behind, oldest 673 days (libxml2). Two fixes (icu, cyrus-sasl2) have no Ubuntu notice of their own, so they read "release date not known", and CHB-24 counts 33 rather than 35 as past the company's days.

    Tested: a new test file covers an rc package ignored; the running kernel with older and newer installed; no running kernel known; one fallback kernel (no missing fixes, no note); leftovers (Ubuntu, Debian, Rocky marks); Rocky and Debian kernels; distinct-fix counting; and the CHB-24 wording. An integration test runs datadogmonitor's shape end to end. CI was green.

    To check: on staging after the deploy, srv-rig-ubuntu's next read shows 35 plus the Kernel fact. In production after release, datadogmonitor (now 6.8.0-151 plus the 149 fallback) shows a believable count, the fallback line and no removal note.
- id: 01M8Y00YH0K7MNRPQ77A5Y2F4H
  author: Steve Vine
  at: 2026-12-03T13:03:13.952389Z
  text: |-
    From Testing, 3 Dec ~12:55: the fallback kernel has already raised vulnerabilities.

    After the clean-up, Version match raised **14 vulnerabilities on datadogmonitor** (VUL-845 onwards), each "The linux 6.8.0 package has a known flaw". They're the same 14 fixes as on Patch level: kernel 6.8.0-151's fixes judged against the 6.8.0-149 fallback, which the server isn't running.

    Add to Done when:
    - After release, Version match's next run on datadogmonitor **closes all 14**.
    - Because they were never really missing, they close saying so: "Closed: kernel 6.8.0-149 is a fallback the server isn't running". Not "Fixed, confirmed by Version match", which would claim a fix was installed.
    - A person's Accepted or False positive still stands.
    - No new ones are raised for the fallback.
    - Test: a fallback kernel's earlier raised vulnerability closes with that reason.
- id: 01M8YC0Z1G5GE7GQC6VRCEN9BN
  author: Steve Vine
  at: 2026-12-03T16:32:57.391701Z
  text: |-
    Pre-UAT on staging (7aa8d8413, E2E Test Company): **Passed**, with the note lines for production

    Steps: Read now on srv-rig-ubuntu and srv-rig-rocky, then each one's details.

    Seen:
    - The Kernel fact is there: running kernel "7.0.0-44-generic". That's the host's kernel, since the test servers are containers.
    - Still 35 missing on Ubuntu, with 2 "no release date" (icu, cyrus-sasl2), as expected. Rocky: the same Kernel fact and 32 missing.
    - "Reboot to finish", the old-kernel and fallback notes and "Left over from an earlier release" are all empty. That's correct here: the test servers have no kernel packages, nothing left over and no removed packages, so those lines can't appear.

    For you to look at: the note lines themselves can only be seen on a real server, i.e. datadogmonitor after release (running 6.8.0-149 with 151 installed, so expect "Reboot to finish" and the old-kernel notes).

    File: ~/compass-uat/sprint-136/COM-2403/srv-rig-ubuntu-patch-level.txt.
assignee: steve
label:
- bug
priority: high
task_status: review
---
**Fix-forward for COM-2398.** Independent. Found 3 Dec on production with datadogmonitor (AST-176, Ubuntu 24.04.5), after the Linux distributions source read. Priority high: the patch level, and CHB-24 on it, are meaningless as they stand.

## What happens now
- datadogmonitor's patch level reads **"Missing 112839 security fixes; the oldest was released 2241 days ago (linux 6.8.0-35.35)"**. Staging's comparable Ubuntu 24.04 server (srv-rig-ubuntu) shows 35.
- Ubuntu's fixes are listed by **source package**, and every kernel package's source is `linux`. Compass judges **every version of a source package found on the server** separately against the release's fixes.
- Steve ran `dpkg-query` on the server. It lists the running kernel **6.8.0-149**, plus **6.8.0-151** installed but not yet booted, plus modules for **about 75 older kernels**: Ubuntu 24.04's 6.8.0-78 to 147, and from earlier releases 5.15.0-101 to 151 (22.04) and 5.4.0-42 to 173 (20.04). The server has been upgraded in place twice.
- Each of those old versions is judged against 24.04's kernel fixes. A 5.4 kernel is "older" than every one, so each misses all of them. That's the six-figure count and the "oldest: 6.8.0-35.35" (24.04's first kernel update).
- Many old ones are probably **removed packages with only config files left** (dpkg status `rc`). They aren't really installed, but they're listed.
- "Released 2241 days ago" is ~2020, before 24.04 existed. That's the CVE's publish date, not when Ubuntu released the fix.

## What Steve wants
- **Only installed packages count.** A package removed with its config files left (`rc`), or otherwise not "installed", is ignored. If the agent's question doesn't read the package's status, it does from now on.
- **The kernel is judged by the kernel the server is running** (the agent already knows it: `uname -r`, 6.8.0-149 here), against the release's kernel fixes.
- **A newer kernel installed but not running** (6.8.0-151 here) shows as **"Reboot to finish: kernel 6.8.0-151 is installed but 6.8.0-149 is running"**. The fixes 151 brings are still counted as missing until the reboot, because they are.
- **Older kernels still installed** are a note, not missing fixes: "76 old kernels are still installed (oldest 5.4.0-42, from Ubuntu 20.04): remove them with `apt autoremove --purge`". The note says how many and the oldest.
- A package left over **from an earlier release** (any package whose version belongs to an older Ubuntu, not just the kernel) isn't judged against the current release's fixes as if it were current. It's listed as left over from the upgrade.
- **The count is of distinct fixes** (one per advisory), not one per package version. The patch level, CHB-24 and the missing-fixes list all use that count.
- **"Released N days ago" uses the date the distribution released the fix** (the USN or advisory date). Where that isn't known, say so rather than using the CVE's publish date.
- The same rules for Debian, and for the Red Hat family's kernels (`kernel`, several versions installed side by side), as they apply.

## Done when
- After datadogmonitor's next read, its patch level shows a believable number of missing fixes: the running 6.8.0-149 against 24.04's fixes, plus anything else genuinely out of date. It also shows "Reboot to finish (6.8.0-151 installed)" and the old-kernels note. CHB-24 is judged by it.
- srv-rig-ubuntu on staging is unchanged (35 or thereabouts).
- A test covers: a running kernel with older and newer kernels installed; an `rc` package ignored; a leftover package from an earlier release; the count of distinct fixes; the fix's own release date.