---
id: 01MAMX4F6H6M7NQH6VJD99J1SP
created: 2026-12-24T20:50:57.36167Z
updated: 2026-12-24T20:53:46.257928Z
type: task
title: 'Polaris can set who owns new vulnerabilities: a company''s default owner and the endpoint owner'
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2717
sprint: shmmcvn
assignee: steve
priority: medium
task_status: active
---
Found 24 Dec while setting up production. The endpoint baseline raised 261 findings on Moneypenny's workstations, and 260 had no owner, because neither Vulnerabilities ▸ Settings ▸ Default owner nor Inventory ▸ Settings' endpoint owner is set. Steve asked Polaris to make him the default owner, but no tool can set either one, only the screens. As a stop-gap I bulk-assigned the 260 to Steve through Polaris.

Findings get an owner when they are raised. An endpoint finding takes Inventory's endpoint owner, or else the company's default owner. Setting either later doesn't change findings already raised.

**Done when:**
- Polaris shows and sets a company's default owner for vulnerabilities, and Inventory's endpoint owner, by name, with the same rights as the screens, after the person agrees. Other settings are left as they were.
- When either is set, Polaris says how many open findings have no owner and offers to assign them, previewing first, rather than assigning them silently.
- Tested against real Postgres.