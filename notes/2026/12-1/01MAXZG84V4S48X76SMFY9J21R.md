---
id: 01MAXZG84V4S48X76SMFY9J21R
created: 2026-12-28T09:25:30.395748Z
updated: 2026-12-28T09:26:00.817556Z
type: task
title: Install the server agent on the 6 servers that don't have it
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2748
sprint: s027cqc
assignee: steve
label:
- chore
priority: medium
task_status: todo
---
**Why:** the directory finds these servers, but Compass has no agent reading them. Without the agent, Compass can't see their exact Windows build, installed software, missing fixes or configuration checks, so their vulnerabilities and patch level are guesses.

**The servers** (production, 28 Dec, Admin ▸ Integrations ▸ Server agent ▸ without an agent)
- MPWXBACKUPGW
- MPWXCSYNC01
- MPWXWEB03
- mpazsqltest4
- mpazsqlvm4
- mpazusmc

(The ISE appliances are in COM-2752 and the three decommissioned servers in COM-2750, so they're not listed here.)

**What to do:** run the company's install script on each server. A server the directory knows joins by itself. If one of them is retired, decommission it in Compass instead and delete its directory account.

**Done when:** all six show under Reporting on the server agent page, and none are left under "without an agent" apart from the ISE appliances.