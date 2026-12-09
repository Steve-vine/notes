---
id: 01M9EEWQ66FF55QN9C6SHH646P
created: 2026-12-09T22:30:54.918744Z
updated: 2026-12-09T22:50:03.472261Z
type: task
title: 'ADR 0195 + sprint plan: workstations become a fleet in Inventory — the Devices tab moves there, and Intune, Automox and SentinelOne feed it through Collection integrations'
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2495
sprint: sajrxtp
comments:
- id: 01M9EF5K302GHTRE6EVDP7PZNE
  author: Steve Vine
  at: 2026-12-09T22:35:45.632493Z
  text: |-
    9 Dec 22:40 GMT: ADR 0195 written as Proposed, in draft PR #2485 (branch docs/com-2495-adr-0195-devices, no auto-merge). Sprint 140 "Devices - Fleet view" (sajrxtp) holds COM-2495 to COM-2504.

    Chain (on the chain): 2496 tab → 2497 feed area → 2498 one row per device → 2499 mapping language → 2500 checks → 2501 software.

    Independent: 2502 staging test sources, 2503 Intune (config), 2504 Automox and SentinelOne (config).

    2496 is also blocked by COM-2494 (sprint 139).

    Open for Steve: who sees the moved tab. Either Inventory viewers only, or the built-in Access Manager, Engineer and Reviewer roles also get View the inventory.
- id: 01M9EFZR7GB1Q7NPT8GQCAVEYF
  author: Steve Vine
  at: 2026-12-09T22:50:02.864809Z
  text: '9 Dec: Steve approved ADR 0195. Its status is now Accepted (2026-12-09), with the Devices tab for Inventory viewers only, as written. PR #2485 is marked ready with auto-merge (squash), and merges when CI is green. The sprint''s build tasks (COM-2496 onward) are no longer blocked by the ADR. COM-2496 still waits on COM-2494 (sprint 139).'
assignee: steve
label:
- brief
priority: medium
task_status: review
---
Steve, 9 Dec 2026: bring workstations up to par with servers. Go with a **fleet view**, not one register entry per laptop. Move the Devices tab from Access Control to Inventory, right of Technology assets. Add an Intune Collection integration, and give the Automox and SentinelOne integrations device feeds that add context.

**Where things stand (production, 9 Dec):**
- ~1,500 enabled Windows devices in Entra ID: ~1,200 Intune-managed, ~1,030 compliant. Some haven't signed in since June.
- What Compass knows about a workstation is Entra ID's record only: name, Windows build, Intune's managed and compliant yes/no, join type, ownership and an approximate last sign-in.
- Nothing reads Intune itself. Automox's one feed covers the Windows Servers group only. SentinelOne has no feed.
- ADR 0108 §3 keeps workstations out of Inventory ("laptops belong to Access Control"). This ADR changes that, for the Devices tab only.

**The decision (ADR 0195, Proposed):** `decisions/0195-devices-a-workstation-fleet-in-inventory.md`, in a draft PR. No code until Steve accepts it.

## Done when
- [ ] ADR 0195 written as Proposed, in a draft PR (no auto-merge).
- [ ] Sprint "Devices - Fleet view" (sprint 140) has its tasks, with chain/independent and blockers marked.
- [ ] Steve accepts (or changes) the ADR; the status flips to Accepted and the PR merges.
