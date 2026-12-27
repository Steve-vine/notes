---
id: 01MAMX4F6H6M7NQH6VJD99J1SP
created: 2026-12-24T20:50:57.36167Z
updated: 2026-12-27T09:49:00.009892Z
type: task
title: 'Polaris can set who owns new vulnerabilities: a company''s default owner and the endpoint owner'
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2717
sprint: shmmcvn
comments:
- id: 01MAN3BKVC1EDQXFFPC91ZW4XT
  author: Steve Vine
  at: 2026-12-24T22:39:42.956326Z
  text: |-
    Pre-UAT, staging 811ee105f (24 Dec, ~22:45).

    **Passed (read):** Inventory's device settings, asked through Polaris on staging, now show who owns endpoint findings: "endpoint_owner: Nobody: each company's own default owner (Vulnerabilities ▸ Settings) has them", with where it's set (Inventory ▸ Settings).

    **Couldn't check (writes):** staging's Polaris connection still lists its old tools, so the new "set the default owner" tool and the new endpoint-owner choice on the device-settings tool can't be called from here until it's reconnected.
    - Setting either for every company on staging would also change the owner of new findings beyond E2E Test Company, so I left them.
    - CI covered them against real Postgres: who can be chosen, the other settings left as they were, the counts of unowned findings, nothing assigned by the tools, the bulk preview of endpoint findings only, and clearing with "nobody".
    - **Steve:** on production, ask Polaris to make you the default owner for Moneypenny. It should ask first, then say how many open vulnerabilities have no owner.
assignee: steve
label: null
priority: medium
task_status: done
---
Found 24 Dec while setting up production. The endpoint baseline raised 261 findings on Moneypenny's workstations, and 260 had no owner, because neither Vulnerabilities ▸ Settings ▸ Default owner nor Inventory ▸ Settings' endpoint owner is set. Steve asked Polaris to make him the default owner, but no tool can set either one, only the screens. As a stop-gap I bulk-assigned the 260 to Steve through Polaris.

Findings get an owner when they are raised. An endpoint finding takes Inventory's endpoint owner, or else the company's default owner. Setting either later doesn't change findings already raised.

**Done when:**
- Polaris shows and sets a company's default owner for vulnerabilities, and Inventory's endpoint owner, by name, with the same rights as the screens, after the person agrees. Other settings are left as they were.
- When either is set, Polaris says how many open findings have no owner and offers to assign them, previewing first, rather than assigning them silently.
- Tested against real Postgres.