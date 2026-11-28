---
id: 01M8HNN08HT2V6E3KQJ3XF1H4T
created: 2026-11-28T18:11:03.569092Z
updated: 2026-11-28T19:41:43.342551Z
type: task
title: 'Red Hat family servers reporting through the agent get their operating system: "Rocky Linux release 9.9 (Blue Onyx)" is read as Rocky Linux 9, so they''re judged exactly like Ubuntu'
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2244
sprint: smfrbak
comments:
- id: 01M8HQQZ65B979KQRSNJ1X3CX6
  author: Steve Vine
  at: 2026-11-28T18:47:37.925723Z
  text: |-
    Done: PR #2251, merged and on staging 193ce3633 (18:41).

    Checked on staging:
    - srv-rig-rocky (AST-70) now reports Rocky Linux, and its patch level is judged by fixes ("security_fixes: judged", Behind). Its missing fixes come from Rocky's own advisories (RLSA-2026:100686 curl, RLSA-2026:100679 expat, RLSA-2026:100487 vim).
    - Asking "who is exposed to CVE-2026-11856?" names srv-rig-rocky: curl-minimal and libcurl-minimal 7.76.1-43.el9, fix 7.76.1-44.el9_9.1.

    In CI: the release lines of Rocky, Alma, RHEL (including "Server release 7.9"), CentOS (Linux and Stream) and Oracle Linux name their distribution and major release. Ubuntu is unchanged.

    Still to come: Rocky's Version match vulnerabilities, at the next hourly raise (19:41). I'll add a line when they appear.

    Found while checking: each fix appears twice for Rocky (once per binary package). Logged as COM-2246 in sprint 131.
- id: 01M8HTV0HEYS0ATTZNRZK0XDYY
  author: Steve Vine
  at: 2026-11-28T19:41:43.342331Z
  text: 'Follow-up (19:41): srv-rig-rocky''s Version match vulnerabilities were raised at the hourly run, 19 of them, one per missing fix. Rocky is now judged end to end: operating system, missing fixes, vulnerabilities and the exposure read.'
assignee: steve
label:
- bug
priority: high
task_status: review
---
**Independent** (naming rules; no migration or API). Found in the pre-UAT pass (28 Nov). Fix forward for COM-2205, and it blocks the Rocky half of COM-2215 and COM-2218.

## What went wrong
On staging, srv-rig-rocky reports through the agent, but its patch level reads "its security fixes can't be told exactly" and nothing is matched for it. osquery on the Red Hat family gives its version as the whole release line, "Rocky Linux release 9.9 (Blue Onyx)", and Compass's operating-system names don't allow the word "release", so the server gets no operating system entry at all: no "Rocky Linux 9" in its software, no distribution to look fixes up for.

The same happens for Red Hat Enterprise Linux ("Red Hat Enterprise Linux release 9.4 (Plow)"), AlmaLinux and CentOS, whose /etc/*-release lines read the same way. Ubuntu and Debian are fine.

## What people see after the fix
- A Rocky, Alma, RHEL or CentOS server reporting through the agent shows its operating system ("Rocky Linux 9") in its software and on its discovered entry, with support dates.
- Its packages are judged against its own distribution's fixes, like Ubuntu's: missing fixes on its Patch level, Version match vulnerabilities, the exposure read.

**Done when:** in CI, the release lines of Rocky, Alma, RHEL, CentOS and Oracle Linux name their distribution and major release; on staging srv-rig-rocky shows Rocky Linux 9 and its patch level is judged by fixes.