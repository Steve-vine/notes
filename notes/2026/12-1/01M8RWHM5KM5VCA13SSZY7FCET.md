---
id: 01M8RWHM5KM5VCA13SSZY7FCET
created: 2026-12-01T13:26:13.939444Z
updated: 2026-12-01T22:49:21.480462Z
type: task
title: 'Rules for discovered software: standing decisions that add new software to the register (or as a new version of an existing entry), match it to an entry, or discard it, as it''s found'
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2340
sprint: s5b5ggc
blocked_by:
- 01M8RWH3GVTDC1BQBW3GKY0DP6
comments:
- id: 01M8SWRNK2ZAKJ6S60ZPJ82R9N
  author: Steve Vine
  at: 2026-12-01T22:49:19.202501Z
  text: |-
    Built and merged: PR #2356 (b7be506f3 on main). Migration 0990_software_discovery_rules (after 0989). New ADR 0192 (software discovery rules); ADR 0114 amended.

    What people now see:
    - **Discovered ▸ Software ▸ Rules**, laid out like Resources' rules. Rules are tried in order and the first match wins. Each can be moved up or down, edited, switched off or on, deleted, or applied to what's waiting.
    - **What a rule matches on:** name (is / starts with / contains), publisher (starts with, so "Microsoft" takes "Microsoft Corporation"), type, where it was found, and an optional major-version range. Capitals don't matter.
    - **What a rule does:**
      - **Add to Software**, with type, owner, review interval and product. Compass suggests the product and the author ticks that it's right before the rule saves, so the Security Feed watches each new entry straight away.
      - **Add as a new version of SFT-n**: a new entry like SFT-n (same owner, type, review interval and confirmed product), at the new version. This is the Edge case.
      - **Match to SFT-n**: if the entry already has its own software, this counts as **part of** it ("Part of SFT-n" under In Inventory).
      - **Discard** with a reason.
    - **When rules run:** each read tries them on newly found software. Software found before the rule existed is filed only when someone applies the rule, after a preview of exactly what each piece would become and what's left waiting and why. Nothing happens until they confirm.
    - **Who filed it:** filings show under In Inventory or Discarded with the rule's name as filer, and the activity log records them as the rule author's decision, "by rule". A rule never changes a person's decision.
    - **Broken rules:** if a rule's target entry is deleted, the rule is marked broken, files nothing and raises an action. If the entry was deleted as a duplicate, the rule follows to the entry it duplicated.
    - **Held additions:** more than 20 new entries from one rule in one read wait on the Rules tab ("Add 21" / "Leave them waiting") and as an action. Matching and discarding are never held.
    - **Make a rule from these:** selecting software on Awaiting a decision opens a rule pre-filled with what the selection shares.
    - **Polaris** can list, preview, add, change and apply rules, with the same permission and asking before applying.
    - The Browser smoke walks Discovered ▸ Software ▸ Rules.

    Decisions worth Steve's eye:
    - **Ordering uses Up/Down buttons**, as the Resources rules do, rather than drag.
    - **"Newly found"** means software the rules have never been tried on. The migration marks everything already found as tried, so the first read after deploy doesn't file the backlog without a preview.
    - **"Counted as part of"** was added so the examples work (Splashtop Updater with Streamer, the Visual C++ runtimes with the Redistributable). A part shows under In Inventory and can be undone, but **doesn't change the entry's deployed-on list, support dates or Security Feed matching**. Only a rule can make a part; a manual Match still needs an entry with no software of its own (COM-2342's Match all adds this for a selection).
    - A blank type means "as found", and a blank owner means the rule's author.
    - "Where found" offers "A Collection integration" as one choice, never a named service (ADR 0147 §9).
    - If an Add would create an entry the register already has, it matches that entry when it can; otherwise the software is left waiting, and the preview says why.
    - Held additions and broken rules are actions for the Inventory team.
assignee: steve
label:
- feature
priority: high
task_status: review
---
**On the chain, after COM-2339** (the Software In Inventory view; rules, their order and what each filed: a migration and an API change). **New ADR**: software discovery rules. It amends ADR 0114 (until now a person adds or discards every piece of discovered software) and follows ADR 0099 §5's resource rules. COM-2341 (Polaris proposes rules) follows this. Steve, 1 Dec, testing production.

## Why
Two servers report through the agent today, and they already bring 53 pieces of software awaiting a decision, after leaving out OS packages. Rolled out to about 100 servers, deciding each by hand is unmanageable. Fast-moving products make it worse: Edge and WebView2 arrive as a new major version every four weeks. Resources already have **Rules**. Software needs the same, so a decision is made once and applied to everything that matches, now and as it arrives.

## What people see
- Discovered ▸ Software ▸ **Rules**, laid out like the Resources rules: a list in order. A piece of discovered software is tried against each rule, top to bottom, and the **first match wins**. Rules can be dragged into order, edited, switched off and deleted.
- **What a rule matches on** (any combination, all must hold):
  - name: *is*, *starts with* or *contains*
  - publisher (e.g. "Microsoft", "SentinelOne, Inc.")
  - type (Application, Runtime, Database, Operating system…)
  - where it was found (Agent, Azure, AWS, GCP, a Collection service)
  - major version (optional, as a range)
- **What a rule does**, one of:
  - **Add to Software**: a new entry for each product and major version that matches, using the rule's type, owner, review interval and **product link** (vendor and product). The rule's author confirms the product link when saving the rule, so the Security Feed watches the new entry straight away.
  - **Add as a new version of an existing entry** (the Edge case): when "Microsoft Edge 159" arrives and the rule names SFT-n (Edge 158), a new entry is made **like SFT-n**, with its type, owner, review interval and product link, at the new version. Old versions stay. Once nothing runs them they read Not deployed and drop out of the default view (COM-2338).
  - **Match to an existing entry**: counts the software as part of an entry that's already there, e.g. Splashtop Software Updater as part of Splashtop Streamer, or the Visual C++ Minimum and Additional Runtimes as part of the Redistributable.
  - **Discard**, with a reason ("Visual Studio component, no product of its own").
- **When rules run**: on every read, for software that's newly found. Each filing shows under In Inventory or Discarded (COM-2339) with the rule's name as filer, and is in the activity log as the rule author's decision, "by rule". Rules **never** change what a person has already decided.
- **Applying to what's already waiting**: a rule can be applied to what's awaiting a decision. A **preview** first lists exactly what it would add, match or discard. Nothing happens until the person confirms.
- **Make a rule from these**: select several pieces of software awaiting a decision, and Compass opens a new rule with the common conditions filled in, as Resources' "Add a rule like these" does.
- **Safety**:
  - A rule whose target entry is deleted is marked **broken** and files nothing until it's fixed.
  - When one read would make a rule add more than 20 new Software entries at once, those additions wait for a person to confirm, shown on the Rules tab and as an action. Matching and discarding aren't held.
- Only someone who can manage the Inventory can create, change or apply rules. Anyone who can see the Inventory can read them.
- **Polaris** can list the rules, preview one, and create, change or apply a rule, under the same permission and with the same preview-before-apply.

**Done when:** on staging, as E2E Admin A in E2E Test Company: a "Discard" rule (publisher Microsoft, name contains "Visual Studio") previews the right items and, once applied, files them under Discarded "by rule"; an "Add as a new version of" rule on an Edge-style entry makes a new entry like it when a new major version is found, with the same owner and a confirmed product link; a "Match to" rule files a component under an existing entry; first match wins when two rules overlap; a person's earlier decision is never changed by a rule; deleting a rule's target marks it broken; more than 20 additions in one read are held for confirmation; "Make a rule from these" fills the conditions in; and the Browser smoke crawl walks Rules. If E2E Test Company has no agent reporting software, seed discovered software for the test, and say which steps used seeded data.