---
id: 01M8SB3RYEFHY7VFJFDXF4DNB6
created: 2026-12-01T17:40:48.718439Z
updated: 2026-12-01T17:40:48.718439Z
type: task
title: 'Who made a change in on-premises AD: Compass reads it from the domain controllers'' Security logs through the server agent, so the Validation tab''s "Changed by" is filled in for AD changes too'
label: feature
task_status: backlog
priority: medium
assignee: steve
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2352
---
**On the chain, needs an ADR** (amends ADR 0045's actor enrichment and ADR 0187's server agent). Steve, 1 Dec, while working out who emptied Domain Power Users (see COM-2351). Not in a sprint.

## Why
About 90% of Moneypenny's accounts and groups are managed in on-premises AD. When one of them changes without a request, Access ▸ Validation can only say "made in AD — who made it isn't recorded". The answer does exist, in the Security event log of the domain controller that made the change ("A member was removed from a security-enabled group", with the admin's account as the Subject). But today someone has to go and look on each domain controller by hand, and those logs roll over within days, so the evidence is often gone before anyone asks. Example: N Berlinski removed from Domain Power Users, observed 25 Nov 18:12. On 1 Dec nobody could say who did it.

## What people should see
- On the Validation tab (and wherever "Changed by" appears), a change made in AD shows **the admin account that made it** and **which domain controller recorded it**, just like an Entra change shows its actor. A trusted account (ADR 0180) is recorded without being sent for validation, as for Entra.
- When it can't be found, the reason says why, in words a person can act on: no agent on any domain controller, a domain controller that isn't reporting, group-change auditing switched off, or nothing in the log for that window.
- Admin ▸ Integrations ▸ Server agent (or the AD integration card) says whether every domain controller is reporting and has the auditing switched on. Without that, AD attribution can't work, so it should be visible rather than silently missing.
- Optional, for the ADR to decide: keep a copy of the matched event with the change, so the evidence outlives the domain controller's log.

## Technical (for the ADR and PR)
- Source: the agent's osquery on each domain controller, via the Windows Security channel (`windows_eventlog` table, or the `windows_events` publisher if we want streaming). Event IDs: 4728/4729 (global group add/remove), 4732/4733 (domain local), 4756/4757 (universal); also 4720/4722/4725/4726/4738 for user created/enabled/disabled/deleted/changed if the ADR widens scope. A matching rule needs the group SID + member SID (Compass already holds on-prem anchors, COM-775) inside the same window `enrich_actors` uses (`_ACTOR_LOOKBACK` 48 h back, `_ACTOR_FORWARD_SLACK` 5 min).
- Query the domain controllers per item (bounded, like COM-395's one filtered query per item), not a sweep of the log.
- Precondition: "Audit Security Group Management" (and User Account Management) set to Success on the Default Domain Controllers policy. A server check (CHB-style) could report it.
- Which servers are domain controllers: the AD read knows the DC computer objects. Match them to agent servers. Check how many of MPWXDC01, MPWXDC02 and MPATLDC01 currently run the agent.
- `_say_made_in_ad` / `AD_ACTOR_REASON` and `mark_ad_only_actors` become the fallback when no domain controller answers, not the only answer. Keep the COM-2351 wording for that case.
- Not Collection, so ADR 0147 §9 doesn't apply, but keep it general: nothing Moneypenny-specific, and domain controllers are found, not named.

**Done when:** the ADR is accepted; on staging, a group membership change made in the test AD shows the admin's account and the domain controller in "Changed by" on the Validation tab, as E2E Admin A in E2E Test Company; each "couldn't find it" reason above is covered by a test; and the domain controllers' reporting and auditing state is visible on the integration screen.