---
id: 01MA0GVEF3E4DYK095BKM5PHTR
created: 2026-12-16T22:51:30.147056Z
updated: 2026-12-17T03:02:17.882742Z
type: task
title: The domain read names the computer accounts it leaves out as "not servers", with the reason for each, and lets a person bring one in
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2590
sprint: szastez
comments:
- id: 01MA0X15YJ5E18C4X5VK90SZ6D
  author: Steve Vine
  at: 2026-12-17T02:24:20.946572Z
  text: |-
    Done — PR #2577, merged to main as fffb4e7a8 (17 Dec). On the chain: it adds a migration (1041_directory_left_out, after COM-2588's 1040) and changes the API (a new list, two new writes, and the connection now says which accounts are treated as servers).

    What changed
    - Each domain read now keeps the computer accounts it left out, up to 500. Each one has its name and DNS name, where it sits (OU, or its container), its operating system ("Not recorded" when empty), approximate last sign-in, whether it's enabled, and why it was left out.
    - On the Active Directory connection's tile, "19 computer accounts left out as not servers" is now a link. It opens the list with a reason filter. The list opens on "No operating system recorded" when there are any; otherwise it shows them all. Reasons read "A workstation (Windows 11 Enterprise)", "A cluster name, not a machine" and "No operating system recorded". The table sorts like any other.
    - Each row has **Treat as a server**. The account then counts as a server from the next read on, reaches Discovered like any other domain server, and stays in through renames (the decision is kept against the account's directory identity, not its name). A treated row shows who decided and when, with **Leave out again** to undo it. Both are written to the connection's activity log as the person.
    - Only an inventory administrator can treat or leave out, and only accounts in the last read's list.
    - Polaris answers "which domain computers did you leave out, and why?" with the same list, filterable by reason, and points to the screen for the change.
    - The Entra ID counts each read as one line, as asked: "… Entra ID devices left out as not servers", "… Azure virtual machines left to the Azure subscription".
    - A read with nothing left out shows no link.

    What Steve should check (after the next deploy)
    - The list fills at the connection's first read after deployment. Before that, the link shows the count from the old read, but the list reads "None left out for this reason." Run Read now on Servers (moneypenny.local) to fill it.
    - On production, open the "19 left out" list and look at the "No operating system recorded" rows first. Those are the ones that could be real servers (Linux, appliances, hand-made accounts).
    - Treat one as a server, run a read, and check it appears in Discovered and stays after a further read. Leave out again, and on the next read it drops out of discovery (it goes Gone, as any server no longer read does).
- id: 01MA0Z6NGTDFZ6GJHGHX9MNY5N
  author: Steve Vine
  at: 2026-12-17T03:02:17.882523Z
  text: |-
    Pre-UAT (staging fffb4e7a8, 17 Dec, E2E Test Company): **Couldn't check**.

    - **Why:** on Admin ▸ Integrations ▸ Active Directory ▸ Configure, "Servers from the directory" is off for E2E Test Company. The domain behind it is the shared moneypenny.local that Test Company reads, so switching it on would pull real servers into the test company. I left it off.
    - **For you after deploy (Test Company on staging, or production after release):**
      1. Run Read now on the Servers (moneypenny.local) connection.
      2. Open "19 left out" and check each computer account has its reason ("No operating system recorded" first).
      3. Try Treat as a server, then Leave out again.
assignee: steve
label:
- improvement
priority: medium
task_status: review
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
