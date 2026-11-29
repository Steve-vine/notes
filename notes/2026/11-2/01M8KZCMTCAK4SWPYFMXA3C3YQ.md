---
id: 01M8KZCMTCAK4SWPYFMXA3C3YQ
created: 2026-11-29T15:39:44.332285Z
updated: 2026-11-29T16:27:54.551657Z
type: task
title: 'A technology asset''s Details tab shows what its server reports through the agent: operating system and build, processor, cores, memory, make, model, serial number, last started and last read, with "Use the server''s" where the asset''s own record is empty or differs'
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2277
sprint: srsrrbg
assignee: steve
label:
- improvement
priority: medium
task_status: active
---
**Independent**, unless the asset's API needs the reported facts added, in which case it joins the end of the chain. Steve raised it on 29 Nov. Follows COM-2205. Goes with COM-2271 (a sensible proposal when the asset is made) and COM-2275 ("Seen by").

## Why
mpwxautomate (AST-71) reports its operating system and build, processor, cores, memory, make, model, serial number, install date and last start through the agent. None of it shows on the asset's **Details** tab. Its own make, model and serial number are empty, and the facts are visible only on the discovered entry. Someone looking at the asset can't see what the machine actually is.

## What people see
- **A "Reported by the server" card on Details:** each server reporting through the agent beneath the asset gets one, read-only, labelled with the source and when it was last read ("Server agent · mpwxautomate.moneypenny.local · read 29 Nov 10:52"). It shows:
  - operating system, version, build and revision;
  - installed on and last started;
  - make, model and serial number;
  - processor and cores, memory;
  - IP addresses.

  Several servers beneath one asset give one card each. It stays in step: each read updates it, and nothing on it can be edited.
- **The asset's own record stays a person's.** Make, model, serial number and form remain the asset's recorded values, never overwritten by a read. Where the asset's value is **empty**, or **differs** from what the server reports, the card offers **Use the server's** next to that value. That copies it into the asset's record, in its history as "from the server agent".
- **Form:** where Form is Not recorded and the server's model says it's a virtual machine (Hyper-V "Virtual Machine", VMware, KVM/QEMU, Xen) or a physical make, the card offers "Use the server's: Virtual" (or Physical), with COM-2271's rules.
- **Memory** shows correctly once COM-2270 is fixed. Until then the card leaves it out rather than showing 0.0 GB.
- **Polaris:** reading an asset includes what its server reports, labelled as such.

**Assumption (my call):** the asset's own fields are never filled automatically on an existing asset. A person's record wins, and the card makes copying one click. COM-2271 fills them when the asset is first made from the server.

## Notes (technical)
- The facts are already kept on the discovered resource (agent_* facts). Read them through the asset's attached agent resources. No new collection is needed.
- Reuse the labels the discovered entry uses ("…, as the server reports it").

**Done when:** on staging, AST-71's Details tab shows the Reported by the server card with Windows Server 2019 Datacenter 10.0.17763.9487, Xeon Gold 5416S × 4, the serial number, "last started 14 Nov", and "Use the server's" beside its empty make, model, serial number and form; using one fills the asset's record and its history says so.