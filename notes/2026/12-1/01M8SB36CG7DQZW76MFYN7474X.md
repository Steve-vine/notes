---
id: 01M8SB36CG7DQZW76MFYN7474X
created: 2026-12-01T17:40:29.712804Z
updated: 2026-12-02T02:19:29.846611Z
type: task
title: A change made in on-premises AD says "made in AD — who made it isn't recorded" on the Validation tab, not "no matching entry in the directory audit log"
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2351
sprint: s5b5ggc
comments:
- id: 01M8SZN7ZKQ0VW0RR02Y3HCSD9
  author: Steve Vine
  at: 2026-12-01T23:39:52.691311Z
  text: |-
    Built and merged: PR #2362 (e6fee49fa on main). Backend only, no migration.

    What production showed (read only):
    - **"Domain Power Users" is synced to Entra**, so the task's guess (an AD-only group) was wrong. In September Compass put a change to it down to the sync app (ConnectSyncProvisioning_MPWXAADC_…), which is only possible for a synced group. N Berlinski is synced too.
    - **Real cause:** while Compass reads AD, a synced group's membership comes from AD, so Compass sees the change in AD at once. Entra Connect copies it across up to a sync cycle later. Its log entry then falls outside Compass's 5-minute search window, so each item aged out after a day as "no matching entry".
    - **Affected:** 8 items on Domain Power Users read "no matching entry": G Williams, S Pitcher, J Munang, W Donald, J Passey, D Dandy and N Berlinski (25 Nov), and M Justice (19 Nov). All are waiting in Recorded changes. A ninth, from 24 Sep, names the sync app. **All 9 are reworded on the first pass after the release.**

    What people now see:
    - A membership change Compass sees in on-premises AD reads **"Made in AD — who made it isn't recorded"** as soon as it's raised, whether the group is AD-only or synced, and whether or not the person is synced.
    - Any change to a group or person only AD holds reads the same, even when the other half is in Entra.
    - A change Entra's log puts down to directory sync reads **"Actor unavailable — made in AD and copied across by directory sync — who made it in AD isn't recorded"**, instead of naming the sync account as if it had made the change.
    - If an Access admin trusts the sync account, its changes still go to Recorded changes as "Made by trusted account …" (trust is checked first, ADR 0180).
    - Polaris reports these the same way.

    Decisions / for Steve:
    - **Changes counted as made in AD:** any membership change to a group whose membership Compass reads from AD. That includes cloud groups written back to AD, matching how Compass already reads them.
    - **How the sync account is recognised:** by name — `ConnectSyncProvisioning_*` (confirmed in this tenant), "Directory Synchronization Accounts", `Sync_*@`, "On-Premises Directory Synchronization Service Account" and `ADToAADSyncServiceAccount@` (from Microsoft's naming).
    - **The sync wording shows in orange.** It reads as "Actor unavailable — …" while the AD wording keeps its dimmed style, because no screen change was made. If Steve wants it dimmed too, that's a small follow-up.
    - No ADR change (ADR 0180 §4 already covers AD-made changes).

    After the release, the N Berlinski / Domain Power Users item in production should read "made in AD — who made it isn't recorded".
- id: 01M8T8SGNP6KF5PPFP5SG9G16M
  author: Steve Vine
  at: 2026-12-02T02:19:29.846244Z
  text: |-
    Pre-UAT: **Passed.** Staging 958a8994e, as E2E Admin A, on Access ▸ Validation in E2E Test Company. Staging's directory copy reads the same tenant, AD included, so the real items were there to look at.

    - **Domain Power Users** (shown as an on-premises group on staging) has nine removals under Recorded changes: N Berlinski, D Dandy, J Passey, S Pitcher, J Munang, W Donald and G Williams (25 Nov), and M Justice (19 Nov). All of them now read **"Made in AD — who made it isn't recorded"**, in the dimmed style. Before, they read "no matching entry in the directory audit log".
    - The directory-sync wording appears too, on items such as "SVC _. VeeamBackup was disabled in the tenant" and "J Munang" (user created): "Actor unavailable — made in AD and copied across by directory sync — who made it in AD isn't recorded".
    - "No matching entry" still appears on some items, for example Melissa Evans / Intune.Users.UK.M to P and Sharon Evans / My Place and intune.users.PAs (1 Dec). I checked those groups: all three are cloud groups, so that wording is right for them.

    Still for Steve after the release: in production, the N Berlinski / Domain Power Users item should read "made in AD — who made it isn't recorded".

    Side note: the Validation tab is very heavy on staging (about 11,000 entries; the page took more than 30 seconds to settle). That's not from this task.

    Screenshot: ~/compass-uat/sprint-136/COM-2351/COM-2351-1-domain-power-users-made-in-ad.png
assignee: steve
label:
- bug
priority: medium
task_status: review
---
**Independent** (backend only, no migration, no API change). Steve, 1 Dec, testing production.

## What happens
Access ▸ Validation shows a removal Compass spotted but nobody requested:

> Member removed — N Berlinski removed from Domain Power Users. Observed Nov 25, 2026, 6:12 pm.
> Actor unavailable — no matching entry in the directory audit log for this change

Domain Power Users is an on-premises AD group (it sits inside Account Operators, Remote Operators and the other operator groups). The change was made in AD, and Compass never looks there for who made a change. But the wording reads as if a lookup failed, or as if the record had gone missing, and Steve was left asking why the information was missing.

Compass already has the right wording for this, *"made in AD — who made it isn't recorded"* (COM-782). It's used when the change's object exists only in AD. It isn't used here because the **person** (N Berlinski) is synced to Entra even though the **group** isn't.

## What people should see
Any change to an object that only AD holds (a group, or a person) reads **"Actor unavailable — made in AD — who made it isn't recorded"** straight away. There's no wait of up to a day, and no implication that a record is missing. That applies even when the other half of the change (the person) is in Entra.

If the group *is* synced to Entra and the change came from AD, Entra's log shows the sync account as the one who made it. That case should say so plainly, e.g. "made in AD and copied across by directory sync — who made it in AD isn't recorded", rather than naming the sync account as if it were a person.

## Technical (for the PR)
- `tasks/directory_sync.py`, `enrich_actors` (~:4377): `_held_only_in_ad` is only consulted when `_audit_filter_id` returns None. A membership item filters on the **user's** Entra id, so a synced user in an AD-only group goes to the Graph audit query. Nothing names the group, and after `_ACTOR_MAX_AGE` (24 h) the item is stamped with the generic reason. Check `_held_only_in_ad(db, item)` **before** building the filter, for every item kind.
- **Reproduce first:** confirm in production that Domain Power Users has no Entra id (`graph_id` null). If it *is* synced, the cause is different: the sync account's entry wasn't matched, or there was no entry. Look at `_best_audit_match` / `_AUDIT_ACTIVITIES` for the sync-initiated "Remove member from group" before changing the wording.
- Sync-initiated entries: `_actor_from` returns kind `app` for "Directory Synchronization Accounts" / the Cloud Sync app. Decide how "Changed by" shows that (see above) without breaking trusted-account matching (ADR 0180).
- Items still waiting for validation with the generic reason whose group or person is AD-only should get the AD wording on the next pass (no migration; `_still_attributable()` already covers them).
- `mark_ad_only_actors` (the AD-only install path) already does the right thing. Keep the two paths agreeing.

**Done when:** a unit/integration test covers a synced person removed from an AD-only group (gets the AD wording at once, no Graph query) and a sync-initiated change to a synced group (the sync wording). On staging, as E2E Admin A in E2E Test Company, an AD-only group's membership change on the Validation tab reads "made in AD — who made it isn't recorded". In production, after deploy, the N Berlinski / Domain Power Users item reads the same.