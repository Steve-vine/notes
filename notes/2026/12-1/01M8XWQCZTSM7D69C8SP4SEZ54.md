---
id: 01M8XWQCZTSM7D69C8SP4SEZ54
created: 2026-12-03T12:05:35.354369Z
updated: 2026-12-03T12:24:39.253608Z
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
assignee: steve
label:
- bug
priority: high
task_status: active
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