---
id: 01M9EF363SZVJGXM9TTZ0FTKPG
created: 2026-12-09T22:34:26.809845Z
updated: 2026-12-09T22:35:09.242099Z
type: task
title: 'Intune Collection integration on production: a read-only Microsoft Graph connection and a Devices feed of Intune''s managed devices (Entra ID device ID, serial, compliance, encryption, primary user, last sync)'
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2503
sprint: sajrxtp
blocked_by:
- 01M9EF16RJN4NJZ6FHV49FJKT3
assignee: steve
label:
- feature
priority: medium
task_status: todo
---
ADR 0195 §5. Steve, 9 Dec: add an Intune Collection integration. Nothing in Compass reads Intune today; the Devices tab only has the managed/compliant yes/no Intune writes back to Entra ID.

**No code.** Everything Intune needs is already in the configuration language: client-credentials sign-in with a token scope, and paging by the next link in the answer.

## Steps
1. **Outside Compass: Steve, or whoever administers Entra ID.** Create an app registration "Compass Collection – Intune" with one Microsoft Graph **application** permission, `DeviceManagementManagedDevices.Read.All` (read only), and grant admin consent. Make a client secret, with its expiry noted in the Secrets register. It's a separate app from Compass's directory app, so this key reads devices and nothing else (ADR 0195 call 3). Allow up to an hour after consent before the first test (Entra's token cache).
2. **In Compass: Claude via Polaris/MCP.** Define the integration:
   - Microsoft Graph `https://graph.microsoft.com/v1.0`;
   - client credentials, token URL for the tenant, scope `https://graph.microsoft.com/.default`;
   - paging by `@odata.nextLink`;
   - test read `/deviceManagement/managedDevices?$top=1`.
   Steve pastes the ID and secret on screen.
3. **The Devices feed: once the feed area is released.**
   - Read `/deviceManagement/managedDevices`.
   - Map: id; deviceName; azureADDeviceId → Entra ID device ID; serialNumber; manufacturer; model; operatingSystem; osVersion; userPrincipalName → primary user; managedDeviceOwnerType → ownership; enrolledDateTime → first seen; lastSyncDateTime → last seen; Managed = yes; complianceState compliant → Compliant; isEncrypted → Encrypted.
   - Daily. Closes by missing from a complete read.
   - Preview, then Steve approves on screen.
4. Software (detected apps) is mapped in the software roll-up task.

## Done when
- [ ] The app registration exists, read-only, consented; its secret is in the Secrets register with an expiry.
- [ ] The integration tests OK on production.
- [ ] The Devices feed is previewed (about 1,200 devices) and Steve has approved it; its first run joins each device to its Entra ID record by device ID.
- [ ] Pre-UAT on staging: Couldn't check with the real service (the staging test sources stand in); checked on production after release.

## Notes
- **Independent** (configuration only). Steps 1–2 can be done now; step 3 waits for the Devices feed area to reach production.
