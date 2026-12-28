---
id: 01MAXZGCFWX5HPYR4W432D6HTJ
created: 2026-12-28T09:25:34.844311Z
updated: 2026-12-28T09:26:09.872759Z
type: task
title: Refuse DESKTOP-89EUFHF on the server agent page
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2751
sprint: s027cqc
assignee: steve
label:
- chore
priority: low
task_status: todo
---
**Why:** a Windows 11 Pro PC, DESKTOP-89EUFHF, tried to join the server agent twice on 11 Dec. The directory doesn't know it, so it has been waiting ever since. It's a desktop, not a server.

**What to do:** on Admin ▸ Integrations ▸ Server agent ▸ Waiting to join, refuse both entries. You could also check who ran the install script on that PC.

**Done when:** nothing is waiting to join.