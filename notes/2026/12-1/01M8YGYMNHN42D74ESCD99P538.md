---
id: 01M8YGYMNHN42D74ESCD99P538
created: 2026-12-03T17:59:04.113249Z
updated: 2026-12-31T09:46:01.729944Z
type: task
title: 'Set-up outside Compass for password reset: Verified ID and Face Check in Entra, the identity address on the Cloudflare Tunnel, and the AD and Entra rights to reset passwords'
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2426
sprint: s6a1ryb
assignee: steve
label:
- chore
priority: medium
task_status: cancelled
---
**Independent** (no Compass code). Sprint 138 "Password Reset". ADR 0194 §9 and Consequences. Staging needs the staging-tenant half of this before COM-2419 onwards can be tested on a real phone. Production needs all of it before go-live.

## Steps (Claude writes the exact notes alongside COM-2418 and COM-2422)
1. **Verified ID** in the Entra tenant, for staging's tenant and production's. Set up the organisation's authority. Create the staff card credential contract (display + rules JSON from COM-2418's setup notes).
2. **Face Check** switched on and billed to an Azure subscription (per-check fee, agreed by Steve 3 Dec).
3. **App permission:** `VerifiableCredential.Create.All` on Compass's Microsoft app registration, with admin consent. Then restart Compass's worker and API so the new permission is picked up.
4. **Cloud-only accounts:** the least Entra permission and role that lets Compass's app set a password (confirmed in COM-2422).
5. **SharePoint:** grant Compass's app read access to the badge photo site, using Compass's own one-site grant wizard.
6. **AD:** add the Reset Password extended right and write access to `lockoutTime` to `compass-ad`'s single domain-root delegation.
7. **Identity address:** a public hostname (for example `id.moneypenny.uk`) on the Cloudflare Tunnel, straight to the frontend service as the agent and vendor portal hosts are. This lives in the infra repo, so Steve makes the change.
8. **Profile photos (optional, Steve's call):** stop staff changing their own profile photo, so Outlook and Teams show the badge photo. Security doesn't depend on this, because the card uses the SharePoint photo.

**Done when:** Admin ▸ Integrations ▸ Staff cards' Test connection and Check photos are green on staging, then on production, and the identity address answers on both.