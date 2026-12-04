---
id: 01M90T9FAMAHHW59VXNYCDV406
created: 2026-12-04T15:20:45.140989Z
updated: 2026-12-04T21:52:47.291175Z
type: task
title: The Active Directory card warns when its default new-starter OU doesn't sync to Entra ID, and says which roles fall back to it
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2432
sprint: s5b5ggc
blocked_by:
- 01M90T938GDVCJF59BB1C1EX02
comments:
- id: 01M91GQ9E305P7G552HA5HVN0R
  author: Steve Vine
  at: 2026-12-04T21:52:46.531599Z
  text: |-
    Built and merged: PR #2435 (351842a84), 4 Dec 21:52 UTC. No migration.

    What people now see (Admin ▸ Integrations ▸ Active Directory, Hybrid):
    - When the Default OU for new starters is Not synced, a red warning under it: "Users doesn't sync to Entra ID: anyone placed here loses their cloud account (mailbox, licences, sign-in). 3 roles fall back to it: Floating, Sales and Support."
    - It names the first ten roles and counts the rest ("… and 244 more"); with roles from more than one company, each says whose it is ("Sales (Acme)"). "Show all N roles" opens a scrollable list grouped by company, each linking to its role page, with a line saying to name an OU on a role or choose a default that syncs.
    - If Compass can't tell yet whether the default syncs: the same note in amber ("Compass can't tell yet whether Users syncs to Entra ID. If it doesn't, anyone placed here loses…").
    - The default-OU picker shows a pill beside each OU (Synced to Entra ID / Not synced / Not known yet); a Not synced OU can still be chosen.
    - The red warning is also one of the Active Directory tile's problems on Admin ▸ Integrations (and its Status tab), so the tile reads Needs attention without opening the card: "The default OU for new starters, Users, doesn't sync to Entra ID: … 254 roles fall back to it." Not known yet doesn't raise it.
    - Choosing a synced default, or clearing it, removes the warning from the card and the tile.
    - ADR 0089 §3: dated Amended block.

    Notes: the roles counted are active roles naming no OU (or whose OU has gone from AD), across every non-archived company, using the same rule as COM-2431 (now one shared helper the Actions queue also uses). With no role falling back, the red warning still shows, saying "No role falls back to it at the moment." No Polaris tool reads the AD card's settings, so Polaris is unchanged.
    **Steve to check:** the card is install-wide, so anyone who manages integrations sees role names from every company. Confirm that's fine.

    Pre-UAT on staging after deploy: mark a managed OU Not synced and make it the default → red warning naming roles; Show all; picker pills; AD tile Needs attention; synced default clears it; unknown → amber, no tile problem.
assignee: steve
label:
- improvement
priority: medium
task_status: review
---
**From Steve's testing on production, 4 Dec (ACR-42).**

## What happened
- The Active Directory card's **default new-starter OU is Users**, which is outside Entra Connect's sync scope.
- Every role with no starters OU of its own sends people there. ACR-42 did, and Entra deleted Joe Newton's cloud account.

## What people see
- On **Admin ▸ Integrations ▸ Active Directory**, beside the default new-starter OU:
  - if that OU is **Not synced** to Entra ID (as learned or set in the sync-scope task), a red warning: "Users doesn't sync to Entra ID: anyone placed here loses their cloud account (mailbox, licences, sign-in). 3 roles fall back to it: …", naming each role;
  - if its state is **not known yet**, an amber note saying so.
- Picking a default shows each OU's sync state in the picker, so a Not-synced one is plainly marked. It can still be chosen, deliberately.
- The warning also shows where integration problems are listed (the integrations overview), so it's seen without opening the card.

## Done when
- On staging, with the default set to an OU marked Not synced, the card shows the red warning and names the roles that fall back to it.
- Changing the default to a synced OU clears it.
- Tests cover the warning and the list of roles.

**Depends on** the sync-scope task logged alongside this one, which gives each OU its sync state.