---
id: 01M8HNN08HT2V6E3KQJ3XF1H4T
created: 2026-11-28T18:11:03.569092Z
updated: 2026-11-28T18:11:05.575197Z
type: task
title: 'Red Hat family servers reporting through the agent get their operating system: "Rocky Linux release 9.9 (Blue Onyx)" is read as Rocky Linux 9, so they''re judged exactly like Ubuntu'
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2244
sprint: smfrbak
assignee: steve
label:
- bug
priority: high
task_status: active
---
**Independent** (naming rules; no migration or API). Found in the pre-UAT pass (28 Nov). Fix forward for COM-2205, and it blocks the Rocky half of COM-2215 and COM-2218.

## What went wrong
On staging, srv-rig-rocky reports through the agent, but its patch level reads "its security fixes can't be told exactly" and nothing is matched for it. osquery on the Red Hat family gives its version as the whole release line, "Rocky Linux release 9.9 (Blue Onyx)", and Compass's operating-system names don't allow the word "release", so the server gets no operating system entry at all: no "Rocky Linux 9" in its software, no distribution to look fixes up for.

The same happens for Red Hat Enterprise Linux ("Red Hat Enterprise Linux release 9.4 (Plow)"), AlmaLinux and CentOS, whose /etc/*-release lines read the same way. Ubuntu and Debian are fine.

## What people see after the fix
- A Rocky, Alma, RHEL or CentOS server reporting through the agent shows its operating system ("Rocky Linux 9") in its software and on its discovered entry, with support dates.
- Its packages are judged against its own distribution's fixes, like Ubuntu's: missing fixes on its Patch level, Version match vulnerabilities, the exposure read.

**Done when:** in CI, the release lines of Rocky, Alma, RHEL, CentOS and Oracle Linux name their distribution and major release; on staging srv-rig-rocky shows Rocky Linux 9 and its patch level is judged by fixes.