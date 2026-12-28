---
id: 01MAXZGB0ZQQP34P1JY81F390C
created: 2026-12-28T09:25:33.343937Z
updated: 2026-12-28T09:26:05.99671Z
type: task
title: Delete the directory accounts of the 3 decommissioned servers (MPWXInjixo, MPWXVeeamBR, MPWXVEEAMENT)
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2750
sprint: s027cqc
assignee: steve
label:
- chore
priority: medium
task_status: todo
---
**Why:** MPWXInjixo (AST-95), MPWXVeeamBR (AST-46) and MPWXVEEAMENT (AST-149) were decommissioned in Compass on 26 Dec, but their computer accounts are still in Active Directory. So:
- they still appear on the server agent page under "without an agent";
- each still holds one open Low vulnerability (VUL-111983, VUL-111984, VUL-111985) that reads "resource still exists, asset decommissioned".

**What to do:** delete the three computer accounts in Active Directory. They're on-premises objects, so it's a manual job.

**Done when:** after the next directory read, the three names have gone from "without an agent". Then tell Claude, who closes the three vulnerabilities.