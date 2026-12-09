---
id: 01M9EEWQ66FF55QN9C6SHH646P
created: 2026-12-09T22:30:54.918744Z
updated: 2026-12-09T22:30:59.524353Z
type: task
title: 'ADR 0195 + sprint plan: workstations become a fleet in Inventory — the Devices tab moves there, and Intune, Automox and SentinelOne feed it through Collection integrations'
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2495
sprint: sajrxtp
assignee: steve
label:
- brief
priority: medium
task_status: todo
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
