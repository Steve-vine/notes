---
id: 01MA0GVEF3E4DYK095BKM5PHTR
created: 2026-12-16T22:51:30.147056Z
updated: 2026-12-16T23:27:09.065558Z
type: task
title: The domain read names the computer accounts it leaves out as "not servers", with the reason for each, and lets a person bring one in
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2590
sprint: szastez
assignee: steve
label:
- improvement
priority: medium
task_status: active
---
Asked for by Steve, 16 Dec 2026, while testing Technology Assets (following COM-2589: where can machines be hidden from a technology asset?).

## What's wrong
The Active Directory connection (moneypenny.local, reading the whole domain) found 71 servers and **left out 19 computer accounts** as not servers. It says only the number. Nobody can see which 19 they are or why they were left out.

A computer account is left out when:
- its operating system isn't a server one (a workstation: Windows 10/11 and the like);
- it is a failover cluster's name object (not a machine); or
- **it has no operating system recorded at all.**

The last case is the risk. A Linux server joined to the domain, an appliance, or an account created by hand can have no operating system on its computer account. Such a server is dropped without any sign: it never reaches Discovered, so nobody can put it in Inventory.

## What people see after the fix
- On the directory connection's tile (Admin ▸ Integrations ▸ Active Directory), "19 left out" becomes a link. It opens a list of the computer accounts left out, one row each, with:
  - name (and DNS name)
  - where it sits (OU)
  - operating system as the directory records it ("Not recorded" where empty)
  - when it last signed in (approximately)
  - whether its account is enabled
  - **why it was left out**, in words: "A workstation (Windows 11 Enterprise)", "A cluster name, not a machine", or "No operating system recorded"
- The list can be filtered by reason. It opens on **No operating system recorded**, the rows worth checking.
- Each row has **Treat as a server**. That computer account then joins discovery like any other domain server (it appears in Discovered on the next read and is kept from then on). The person's decision is recorded with their name and can be undone ("Leave out again").
- Polaris can answer "which domain computers did you leave out, and why?" with the same list.
- Entra ID's counts (devices that aren't servers, and Azure machines left to the Azure subscription) say what they are in one line each. They don't need a list: the devices are on the Devices tab, and the Azure machines come from their subscription.

## Done when
- [ ] The tile's left-out count opens the list of left-out computer accounts with name, OU, OS, last sign-in, enabled, and the reason in words.
- [ ] Filter by reason; it opens on No operating system recorded when there are any.
- [ ] Treat as a server brings an account into discovery on the next read and keeps it there across reads. Leave out again reverses it. Both are in the activity log.
- [ ] Polaris lists the left-out accounts with their reasons.
- [ ] A read with nothing left out shows no link.

## Notes
- The rule is `core/discovery/directory/scope.py` `is_server()`: no OS → False; a cluster-name SPN → False; "server" in the OS → True; otherwise False if the OS starts with a workstation name (`_NOT_SERVERS`). `directory_sync.py` `_ask()` counts misses into `sync_left_out["computers"]` and keeps nothing about them. Keep a small list per read (name, DN/OU, OS, last logon, enabled, reason), capped, alongside the count.
- "Treat as a server": a per-connection list of computer-account objectGUIDs that `is_server` treats as True (identity is the objectGUID, ADR 0108 §5, so a rename keeps the decision).
- **On the chain:** the connection response gains the left-out list, and "treat as a server" is a new write, so OpenAPI and schema.d.ts change. Whether it needs a migration depends on where the override list is kept: on the connection's JSON config it doesn't.
- Production, 16 Dec: Servers (moneypenny.local) has `left_out` 19 and `devices_left_out` 2083 (Entra ID devices that aren't servers).
