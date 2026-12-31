---
id: 01M8YGW57MDQSF41NNPDQQ2K09
created: 2026-12-03T17:57:42.772944Z
updated: 2026-12-31T09:46:01.576784Z
type: task
title: 'Password reset set-up in Admin: the staff card connection to Microsoft, the SharePoint badge photo folder matched by employee ID, and Compass''s identity address for phones (with ADR 0194)'
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2418
sprint: s6a1ryb
comments:
- id: 01M8YH201TZ2QVE896BHBSK56P
  author: Steve Vine
  at: 2026-12-03T18:00:54.073829Z
  text: 'ADR 0194 drafted as Proposed: draft PR #2425 (https://github.com/RootCause-IT/compass/pull/2425), branch docs/com-2418-adr-0194-password-reset. Docs only, with no auto-merge. When Steve accepts it, flip the status to Accepted and merge (or fold it into this task''s PR).'
assignee: steve
label:
- feature
priority: medium
task_status: cancelled
---
**On the chain** (migration + API). First in sprint 138 "Password Reset", planned with Steve on 3 Dec 2026. Decision record: ADR 0194 (Proposed). Steve accepts it before this is built.

## Why
Everything else in the sprint needs three things to exist first. Compass must be able to issue and check a staff card through Microsoft. It must know where each person's badge photo is. And people's phones must have an address they can reach without Twingate.

## What people see
- **Admin ▸ Integrations ▸ Staff cards.** Shows the Microsoft connection Compass already uses, with the extra permission it needs (shown as missing until granted), the card details set up in Entra, and **Test connection**.
- **Badge photos.** An admin chooses the SharePoint site and folder, using the same one-site grant wizard Compass already uses for SharePoint. Compass matches each file to a person by **employee ID** (file name = employee ID). **Check photos** shows: photos found, people matched, and lists of photos with no matching person, people with no photo, people with no employee ID, and employee IDs used by two people.
- **Identity address.** The public address phones use (for example `id.moneypenny.uk`), with a check that it answers. Main Compass stays private.
- Settings that the later tasks read are only shown once those tasks exist.

## Notes (technical)
- Microsoft Entra Verified ID Request Service API. Compass is the issuer. The custom credential uses the idTokenHint/claims flow and has a `photo` claim (the Face Check source), `employeeId`, the account's object id, and name. It needs `VerifiableCredential.Create.All` on the existing app registration. Setup notes give the display and rules JSON for the credential contract.
- The identity host follows the narrow-public-host pattern (ADR 0051, ADR 0143 §5, ADR 0187 §3). Frontend host rules serve only the identity pages and Microsoft's callbacks, and every other path is 404, including `/api/v1`. Extend `scripts/ci/check-portal-host-boundary.sh`. Callbacks are authenticated with a per-request secret header. Per-address limits follow the ADR 0120 amendment.
- Badge photos are read through Graph with Sites.Selected. Store a hash and last-modified per photo, so COM-2420 can notice changes. Resize or recompress to the size the credential accepts.
- Merge ADR 0194 in this PR, as Accepted once Steve has accepted it.
- Set-up outside Compass (Verified ID, Face Check billing, permissions, the hostname) is COM-2426.

**Done when:** on staging, Test connection is green against the tenant staging uses. Check photos on a test folder lists matched and unmatched people correctly. The identity address returns 404 for anything that isn't its own (the boundary script is green). The Browser smoke is green.