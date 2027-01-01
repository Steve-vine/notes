---
id: 01MB8H8NJVGJSEYHNDKPQW2QBM
created: 2027-01-01T11:48:20.699829Z
updated: 2027-01-01T20:04:16.190452Z
type: task
title: 'Discovered ▸ Products: a Rules view listing every rule, where one can be edited or withdrawn'
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2812
sprint: svc4rgm
comments:
- id: 01MB90C7KAR37B2FXXED7QVFK8
  author: Steve Vine
  at: 2027-01-01T16:12:26.090397Z
  text: |-
    Built and merged (PR #2786), for staging with the rest of sprint 147. ADR 0209.

    Products has a Rules view listing every rule, opening on the approved ones, with filters for kind and state, search and sorting. Each rule has its own address and every wording it has had, and a product's window names the rule behind each title. Edit keeps the rule's number: the change waits for approval while the rule works as it was, or someone who can approve saves and approves in one go. A rule can be withdrawn with a reason after a preview, and a proposal can be corrected before it's decided. Polaris can read and edit a rule too.

    Checked: full unit suite (6,713) and 74 screen tests passed. It has a database change (1082).
- id: 01MB9DMQNYAKMHWZ7JW0S53KTB
  author: Steve Vine
  at: 2027-01-01T20:04:16.190226Z
  text: 'Pre-UAT on staging (E2E Test Company, 1 Jan): Passed. Edited SMR-2 as one admin: it kept its number and stayed Approved with the edit waiting. A second admin rejected it with a reason; the rule was unchanged and its history shows both. Screenshots: ~/compass-uat/sprint-147/COM-2812/.'
assignee: steve
label:
- improvement
priority: medium
task_status: review
---
**Steve, 1 Jan 2027 (testing production on v0.73.0):** after Essential Apps Host was mapped and approved (SMR-855): "Where can I view that mapping now?" Told that no screen shows an approved rule, and shown the view below: "Yes, log that as a task in sprint 147. Also add the ability to edit a rule."

## What's wrong
An approved rule leaves Waiting for approval and isn't shown anywhere else. Nobody can see on screen which rule mapped a title, who approved it or why, and it can only be changed or withdrawn through Polaris.

## Fix
1. **A Rules view** in Products, after Waiting for approval: every rule the company has, as a standard list with search, sort and pages.
   - Columns: Rule (SMR-n), Kind, What it matches, What it gives (a product, how a version reads, a decision), State, Proposed by, Decided by, Decided on.
   - Filters: Kind (title, version, catalogue decision, advisory decision) and State (approved, waiting, rejected, withdrawn). It opens on approved.
2. **A rule's own window:** all of that, its evidence, its reason if rejected or withdrawn, how many machines it covers now, and its history. It has its own address, so it can be linked to.
3. **Edit**, on an approved rule:
   - Opens the same form as Propose, filled in, for every kind of rule. A rule with more steps than the form can show says so, and its steps are never lost by saving.
   - Shows a preview of what would change before saving, and asks why.
   - Someone who can approve rules can save and approve in one go. Anyone else who can propose sends it to Waiting for approval, and the rule keeps working as it was until it's approved.
   - The rule keeps its number. Its history shows each earlier wording, who changed it, when and why.
   - An edit that breaks a benchmark case can't be approved, as now.
4. **Edit a waiting proposal:** the person who proposed it, or someone who can approve, can correct it before it's decided.
5. **Withdraw**, on an approved rule, with a reason, after a preview. Withdrawn and rejected rules are kept and can't be edited.
6. **In a product's window**, each title shows the rule that maps it, linked to the rule. One from Compass's own map says "Compass's map" and can't be edited here.
7. Polaris can edit a rule too, with the same preview and approval. Everything is in the activity log.

## Done when
- From Essential Apps Host in Phone system apps, one click opens SMR-855 and shows who approved it and why.
- Changing a rule and approving it changes what it maps, under the same number, with the earlier wording in its history.
- Withdrawing a rule on screen does what it does through Polaris today.

On the chain: a migration (the earlier wordings) and an API change. Check when building whether it needs an ADR (it extends ADR 0203 §5, §6, §11). Not started: waiting for Steve.