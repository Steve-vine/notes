---
id: 01M9EF363SZVJGXM9TTZ0FTKPG
created: 2026-12-09T22:34:26.809845Z
updated: 2026-12-11T11:45:54.773943Z
type: task
title: 'Intune Collection integration on production: a read-only Microsoft Graph connection and a Devices feed of Intune''s managed devices (Entra ID device ID, serial, compliance, encryption, primary user, last sync)'
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2503
sprint: sajrxtp
blocked_by:
- 01M9EF16RJN4NJZ6FHV49FJKT3
comments:
- id: 01M9J9BYSGFB0S8MB59G3Z1VGD
  author: Steve Vine
  at: 2026-12-11T10:11:20.4962Z
  text: |-
    11 Dec: Steve created the Entra app registration "Compass Collection – Intune" with DeviceManagementManagedDevices.Read.All and admin consent (step 1). Step 3: I added the "Intune" Collection integration on production through Polaris (https://compass.moneypenny.uk/admin/integrations/collection/9b259f69-3ecf-450e-8d45-a24a8e53478a):
    - Address: https://graph.microsoft.com/v1.0.
    - Sign-in: client credentials. Token address https://login.microsoftonline.com/{app_ref}/oauth2/v2.0/token, where each account gives its tenant ID. Scope https://graph.microsoft.com/.default.
    - Paging: next link (value / @odata.nextLink).
    - Test read: /deviceManagement/managedDevices?$top=1.
    Next: Steve adds the Moneypenny account (client ID, secret, tenant ID) on screen and tests it; then the Devices feed.
- id: 01M9JBFD5WN7GSBWJ5XZ48J62H
  author: Steve Vine
  at: 2026-12-11T10:48:10.684019Z
  text: |-
    11 Dec: Steve's Intune account tested green on production. I set up step 3, the "Devices" feed on the Intune integration, through Polaris:
    - Read: /deviceManagement/managedDevices (value).
    - Mapping as the task lists: id, deviceName, azureADDeviceId → Entra ID device ID, serial, make/model, OS/version, UPN → primary user, ownership, enrolled → first seen, lastSync → last seen, Managed = yes, complianceState → Compliant, isEncrypted → Encrypted.
    - Runs daily and closes by missing.

    The preview took two fixes. 5 devices have no deviceName in Intune, so their name now falls back to the serial number, then the Intune ID. The same 5 have ownership "unknown", which is now left blank rather than guessed.

    Preview: 1,192 read, 1,192 mapped, 0 problems, 1,192 new. Waiting for Steve to approve on screen. Software (detected apps) is to follow as a separate change once the first run looks right.
- id: 01M9JCCJZHAZVWHRT7E1HH2VEC
  author: Steve Vine
  at: 2026-12-11T11:04:06.897317Z
  text: |-
    11 Dec 11:03: Steve approved the Devices feed. Its first run applied 1,192 devices, all mapped, with no problems.

    How they joined:
    - 1,187 joined their Entra ID device by the Entra ID device ID (e.g. MP-32998: Entra ID + Intune on one row; non-compliant, last seen 16 Jun).
    - The other 5 are the nameless Intune records: no name, no serial, OS 0.0.0.0, last sync 0001-01-01 (Intune's "never"). They are kind "other", so the workstation checks don't judge them. They show "last seen 0001-01-01". Leave them, or have the read skip records with no deviceName (that change would need re-approval).

    Coverage: 381 workstations in Compass aren't in Intune. Of the first 200 listed (the tool shows no more), most were last seen in 2024–2025. 26 were seen since 1 Nov: 14 Macs and 12 Windows PCs, such as MAC-00002…MAC-00018, DESKTOP-EO4P051, EdsLaptop and MP-08008.

    Still open on Done when: the client secret's entry in the Secrets register with its expiry (Steve). Software (detected apps) is a separate follow-on.
- id: 01M9JEJSZ81BTHR9DZTFQKN9E8
  author: Steve Vine
  at: 2026-12-11T11:42:27.816805Z
  text: |-
    11 Dec: Software added to the Intune Devices feed (step 4).

    - **Graph v1.0 has no per-device detectedApps** ("Resource not found for the segment 'detectedApps'"); only beta has it. Staging's fake Intune answers the v1.0 path, so it didn't show this.
    - **Integration:** base URL is now https://graph.microsoft.com and the test read is /v1.0/deviceManagement/managedDevices?$top=1. The account re-tested green.
    - **Feed reads:**
      - devices from /v1.0/deviceManagement/managedDevices;
      - then, per device, /beta/deviceManagement/managedDevices/{id}/detectedApps, attached as apps (on 403, skip);
      - max_follow 2,000; limits 120 s with retry.
    - **Mapping:** software is name ← displayName, version, publisher. Publisher is tidied from Store certificate subjects: O="…" or O=…, otherwise the raw value unless it starts with CN=, in which case it's blank.
    - **Preview (a sample of 25 devices' follow-on reads):** 25 mapped, no problems, 25 updated. 1,482 app entries, none still certificate-style, 411 blank publisher (mostly Android and Store apps with only a GUID).
    - **Risk:** beta can change. If it does, the run fails and the fix is to drop the follow-on read.

    Waiting for Steve to approve on screen. Until he does, the feed doesn't run (it's back to waiting).
- id: 01M9JES42NY2F1PTRMV1ACA765
  author: Steve Vine
  at: 2026-12-11T11:45:54.773617Z
  text: |-
    11 Dec ~11:50: the first run with software (approved by Steve) failed: "The service kept asking Compass to slow down". Graph throttled the ~1,200 per-device /beta detectedApps reads, and Compass fails the whole run after four retries.

    I also tried a single read, /beta/deviceManagement/managedDevices?$expand=detectedApps. Graph accepts it but returns every device with an empty detectedApps.

    The feed is back to devices only: /v1.0/deviceManagement/managedDevices, mapping as before, no software. It previewed 1,192 mapped, 0 problems, and is waiting for Steve to re-approve. The integration's base URL stays https://graph.microsoft.com with the /v1.0 test read.

    Software from Intune now waits on COM-2531 (paced follow-on reads, and throttling waited out rather than failing the run). Step 4 is otherwise done.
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
