---
id: 01M9EB3Q0VK27QWC3SG7MYT1J1
created: 2026-12-09T21:24:49.819845Z
updated: 2026-12-10T03:43:28.545876Z
type: task
title: 'Inventory Discovered: suggest which existing technology asset a discovered resource belongs to ("Attach to AST-n …"), attach automatically when IP address and name both fit one asset, spot the same machine seen by two sources, and move an attachment with a reason'
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2492
sprint: sb9n123
comments:
- id: 01M9EMBCTSP0MW21ZVH1KB1CDS
  author: Steve Vine
  at: 2026-12-10T00:06:18.713557Z
  text: 'Built, PR #2489 (stacked on COM-2491''s #2488; migration 1019). Rules first, then Compass attaches only when IP address AND name both fit one asset (activity line "Compass attached …: its IP address and name both fit"); otherwise up to three "Attach to AST-n …" suggestions (name → same machine from another source → alias → serial → IP). Accept suggestions previews first. In Inventory: How + Attached columns, How filter, Move… with a reason (logged on both assets). Polaris lists suggestions/how, moves only with a reason, and has Accept suggestions (preview then confirm). ADR 0099 amended. Local: 4 new integration tests, discovery suite 67, unit 5,483, frontend inventory 324 all green. Stays Active until it merges and passes pre-UAT on staging.'
- id: 01M9F0RGEDZ14F86RTWDC2MASN
  author: Steve Vine
  at: 2026-12-10T03:43:11.308921Z
  text: |-
    Pre-UAT (Claude, staging ccc29f4b2, E2E Test Company): **Passed**

    - A suggestion by alias: I gave AST-86 the alias grace.hopper@e2e.example. The CRM account resource then showed "Attach to AST-86 … its alias grace.hopper@e2e.example".
    - Accept suggestions: the preview read "1 resource to 1 asset" and "Left as they are: 2 resources with no suggestion". After accepting, the attach is on AST-86's History: "attached crm account grace.hopper@e2e.example to AST-86".
    - In Inventory: the row shows AST-86, a Move… button, How "By hand", and "10 Dec 2026 · E2E Admin A".
    - Move with a reason, to AST-85: logged on both assets as "moved crm account grace.hopper@e2e.example to AST-85 from AST-86: Pre-UAT COM-2492: belongs to the laptop".

    Couldn't check:
    - Compass attaching by itself when the IP address and name both fit one asset: no discovered resource on staging carries an address.
    - Polaris: needs the AI provider.

    Screenshot: ~/compass-uat/sb9n123/COM-2492/2492-in-inventory.png
assignee: steve
label:
- improvement
priority: medium
task_status: review
---
Steve, 9 Dec. This applies the vulnerabilities matching model (COM-2484/2485) to Inventory.

**Today:**
- A discovered resource (from Azure, AWS, Google, the directory, the server agent or a Collection feed) is only proposed as "make it an asset" or "make it a part". Compass never suggests **which existing asset** it is.
- So every resource needs a person or a discovery rule.
- The same machine can show twice: from Active Directory and again from its cloud's connection.
- Fixing a wrong attachment means detach, then attach.

Attached resources are also what makes Vulnerabilities match automatically. Attaching Azure's and AD's records to the hand-entered register servers (AST-1 MPATLHVHOST1 and the rest) fixes their vulnerability matching too.

## What people see
**The order for a resource awaiting a decision; first answer wins:**
1. **Already attached:** it stays. The identity is the resource's own ID, so a rename moves nothing. Same as today.
2. **Discovery rules**, in order, as today.
3. **Automatic, when it's certain:** the resource's **IP address and its name both fit one asset** (name = the asset's own name or one of its aliases, capitals ignored, short form of a full DNS name). Compass attaches it, recorded as "Compass: IP address and name".
4. **Otherwise it waits**, now with suggestion buttons **"Attach to AST-1 MPATLHVHOST1"**, ranked:
   1. the asset's own name
   2. an alias
   3. its serial number (a physical machine's)
   4. its IP address
   
   Up to three buttons. "Make it an asset" and "Make it a part" stay as they are.

**The same machine seen twice:** when a resource's name or IP fits another resource already attached to an asset (e.g. an AD computer and an Azure VM), the suggestion says so: "Attach to AST-12 MPWXSQLVM1 · same machine as its Azure VM mpwxsqlvm1".

**Accept suggestions:** select rows, then Accept. It attaches each row that has exactly one suggestion, after a preview ("31 resources onto 27 assets"). Rows with none or several are left and counted.

**Move:** on an attached resource, **Move to another asset**, with a reason, in one step (today it's detach plus attach). Its facts, IP addresses and installed software follow to the new asset as they would on a fresh attach.

**The In Inventory view gains:**
- a **How** column and filter: By hand, Rule (named), IP address and name, Server agent, Before 10 Dec
- **Attached by / on** columns
- standard list view throughout

Detach stays as the undo.

**Activity log:** automatic attachments, Accept suggestions and Move each write an activity line with the reason. The link between a resource and an asset is audited like the asset itself.

## Done when
- [ ] Order as above, each step tested:
  - IP + own name attaches
  - IP + alias attaches
  - name only, IP only, serial only → a suggestion
  - a rule wins over automatic
  - an attached resource never moves on rename
- [ ] Suggestions are ranked name → alias → serial → IP, up to three, with "same machine as …" when another source's resource is attached.
- [ ] Accept suggestions: preview, then attach single-suggestion rows only.
- [ ] Move with a reason works in one step, and facts follow.
- [ ] In Inventory shows How and Attached by/on, filterable, in the standard list.
- [ ] Activity lines for automatic attachments, accepts and moves. The link table is audited.
- [ ] Polaris (list discovered, attach) gives the suggestions, accepts them after the preview, and moves with a reason.
- [ ] On production: Azure's and AD's records for the register servers (MPATLHVHOST1, MPATLDC01, mpwx*) show "Attach to AST-n" suggestions, and Accept suggestions clears most in one go. Their vulnerabilities then match automatically (with COM-2484).

## Notes (implementation)
- Rules and attach: `core/discovery/rules.py` (run after each read: azure_sync, directory_sync, gcp_sync, feeds/inventory). `core/discovery/review.py` (attach, detach, proposal). The suggestion step goes after rules, in the same post-read pass; compute suggestions when listing.
- Keys: the resource's name / dns_name / short name, its IP addresses (facts) and serial, against the asset's name, aliases, `ContainerIpAddress` and serial (`SERIAL_KEY_SQL`). Reuse the key helpers COM-2484 builds in `core/vulnerabilities/matching.py`; move them somewhere shared rather than copying.
- `TechnologyAssetResource` gains how it was attached (attached_by / filed_by_rule_id already exist; add the automatic kind). Add it to `_AUDITED_TABLES` in `db/audit.py`.
- The server agent → directory join (`core/server_agent/joining.py`) is unchanged.
- **Amends ADR 0099 §4** (proposals). Write the amendment.
- **On the chain** (migration, API). After COM-2484, since it shares the key helpers.
