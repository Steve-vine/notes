---
id: 01M9E99Y7GQ2B9CCCBTX3NR62F
created: 2026-12-09T20:53:16.656319Z
updated: 2026-12-09T22:48:02.140428Z
type: task
title: 'Vulnerabilities matching: matches are kept and checked first, then rules, then IP address together with a name or alias (or an attached cloud/agent record); everything else waits on Unmatched with one-click "Match with AST-n …" suggestions'
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2484
sprint: sb9n123
comments:
- id: 01M9EFVYTCWEPNF91DG0MKADGT
  author: Steve Vine
  at: 2026-12-09T22:47:58.540821Z
  text: |-
    Pre-UAT: **Passed** on staging 40d10d6b5, with the Browser smoke green. Signed in as e2e-admin-a in E2E Test Company. Screenshots are in ~/compass-uat/sb9n123/COM-2484/.

    Set-up: four assets, AST-81 to AST-84.
    - AST-81 PREUAT-2484-HOST1: own name only.
    - AST-82: alias preuat-2484-aliased.
    - AST-83: IP 192.0.2.84.
    - AST-84 preuat-2484-both: IP 192.0.2.85.
    Then I imported a Nessus file with 5 hosts.

    1. The import preview said "New vulnerabilities 2, waiting on Unmatched 8". Only preuat-2484-both matched automatically, because its IP address and its name both fit AST-84 (placed "ip_and_name"). An IP, a name or an alias alone was not matched. (01)
    2. Unmatched showed one suggestion per row (02):
       - "Match with AST-81 PREUAT-2484-HOST1" on preuat-2484-host1.e2e.example: own name, and the full name fits the short one.
       - "Match with AST-82" on the alias.
       - "Match with AST-83" on the IP address.
       - A plain Match button on preuat-2484-none.
       - Two buttons on an older 10.20.0.5 that fits two assets equally.
    3. Pressing "Match with AST-81" matched it: "2 vulnerabilities added to PREUAT-2484-HOST1".
    4. Accept suggestions on all four remaining rows:
       - The preview said "2 targets, 4 findings onto 2 technology assets. Left as they are: 1 has no suggestion, 1 has several." (03)
       - Accepting said "2 targets matched onto 2 technology assets · 4 vulnerabilities added".
    5. Editing AST-84:
       - Typing alias preuat-2484-ip-asset warned "preuat-2484-ip-asset is already AST-83 preuat-2484-ip-asset's name. A finding with that name would be suggested for both." (04) It could still be saved.
       - Adding alias preuat-2484-none and IP 192.0.2.99 and saving placed preuat-2484-none on AST-84 straight away (ip_and_name). No preuat-2484 target was left on Unmatched.
    6. Existing placements are unchanged and labelled with how: discovery 8, person 12, rule 3, name or address 2.
    7. Polaris (vulnerabilities_list_unmatched on staging) lists each suggestion with its reason, e.g. "AST-50 … (its IP address 10.20.0.5)".

    For Steve on production: check that Automox's and Azure's MPATLHVHOST1 show "Match with AST-1 MPATLHVHOST1", and that Accept suggestions clears the register servers.
assignee: steve
label:
- improvement
priority: medium
task_status: review
---
Steve, 9 Dec, using production. Automox's MPATLHVHOST1 (and Azure's "mpatlhvhost1", 146 findings) sat on Unmatched although AST-1 MPATLHVHOST1 exists. Today Compass matches on an asset's aliases, attached discovered resources and IP addresses, each alone, but never on the asset's own name. So every server entered by hand from the register stays unmatched. Steve's design replaces the order.

## What people see
**How a target is matched, first answer wins:**
1. **A stored match**: a server already matched (by hand or automatically) stays where it is. Every later finding from that source goes straight to its asset. This is today's behaviour; COM-2485 lists them on a new Matches tab.
2. **The company's matching rules** (Settings), in order, as today.
3. **Automatic, when it's certain:**
   - the target's **IP address and its name both match one asset**, the name being the asset's **own name or one of its aliases**; or
   - the target is an asset's **attached cloud or agent record** (an Azure / AWS / Google resource ID, or a server agent), an exact identity, as today.
   An automatic match is stored like a manual one (step 1) and is never re-checked.
4. **Otherwise it waits on Unmatched**, now with **suggestions**. Each line shows a button **"Match with AST-1 MPATLHVHOST1"** for the asset it most likely belongs to, by:
   1. the asset's **own name**
   2. one of its **aliases**
   3. its **IP address** (single addresses, then the narrowest range)
   
   - Pressing the button makes a manual match (step 1).
   - If two assets fit equally, each gets its own button, up to three.
   - Names are compared without capitals, and a full name (mpatlhvhost1.corp.local) also fits its short form.
5. **No suggestion:** the line has a **Match** button, which replaces "Place on technology asset" in the row menu. It opens the same asset picker.

**Several at once:** select rows, then **Accept suggestions**. This matches each selected row that has exactly one suggestion, after a preview ("23 servers, 1,412 findings onto 19 assets"). Rows with none or several suggestions are left and counted.

**What a match changes:**
- **Saving an alias or IP address** on an asset checks Unmatched again straight away, as saving a rule does. Today an alias waits for each source's next read.
- **An alias that's already another asset's name or alias** gets a warning naming that asset. It can still be saved.

**Existing placements stay where they are.** They become stored matches, with how they were placed (by a person, a rule, a discovered resource, or "a name or address", for today's alias-only and IP-only matches).

**This changes one thing:** a target known only by an IP address, or only by an alias, is no longer matched automatically. It is suggested instead. A rule still matches automatically.

## Done when
- [ ] Order as above, each step tested:
  - a stored match wins over a rule
  - a rule wins over IP + name
  - IP + own name matches
  - IP + alias matches
  - an attached Azure resource ID matches
  - name only, alias only, or IP only → a suggestion, not a match
- [ ] Suggestions show in order name → alias → IP, one button per fitting asset (up to 3). Pressing one matches it, and later findings from that source follow.
- [ ] Accept suggestions on a selection: the preview counts, then it matches only single-suggestion rows.
- [ ] Match replaces "Place on technology asset". Placing works as before.
- [ ] Saving an alias or IP places waiting targets straight away. The duplicate-alias warning names the other asset.
- [ ] Existing placed targets are unchanged and carry how they were placed.
- [ ] On production: Automox's MPATLHVHOST1 and Azure's mpatlhvhost1 show "Match with AST-1 MPATLHVHOST1". Accept suggestions clears the register servers in one go.
- [ ] Polaris (list unmatched, place, preview) gives the suggestions, and can accept them after the preview.

## Notes (implementation)
- `core/vulnerabilities/matching.py` (`known`, `place_unmatched`): split "known" into certain (IP + name/alias, attached resource / agent IDs and folds) and suggested (own name → alias → IP → range). Add the asset's own name to the suggestion keys. Rules move to before the certain-known step.
  - **This amends ADR 0129 §3b** (and the COM-1374 / COM-1777 amendments). Write the amendment.
- `vulnerability_targets.placed_by` gains how: `person`, `rule`, `discovery` (attached record), `ip_and_name`, and `name_or_address` (legacy, for existing alias/IP placements). Suggestions are computed when listing, not stored, so they stay current.
- Rematch on alias save in `api/v1/containers.py` (create and update), as `save_addresses` does for IPs.
- No per-service logic (ADR 0147 §9): all of this is general.
- **On the chain:** placed_by values, API for suggestions and accepting them, and schema.d.ts. COM-2485 (the Matches tab) stacks on this. COM-2486 (a feed can send an address) is independent.
