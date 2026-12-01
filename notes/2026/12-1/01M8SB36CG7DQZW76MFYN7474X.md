---
id: 01M8SB36CG7DQZW76MFYN7474X
created: 2026-12-01T17:40:29.712804Z
updated: 2026-12-01T17:40:31.723059Z
type: task
title: A change made in on-premises AD says "made in AD — who made it isn't recorded" on the Validation tab, not "no matching entry in the directory audit log"
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2351
sprint: s5b5ggc
assignee: steve
label:
- bug
priority: medium
task_status: backlog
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