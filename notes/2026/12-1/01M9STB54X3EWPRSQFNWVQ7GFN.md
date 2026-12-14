---
id: 01M9STB54X3EWPRSQFNWVQ7GFN
created: 2026-12-14T08:22:41.053585Z
updated: 2026-12-14T12:05:11.146137Z
type: task
title: 'Inventory ▸ Devices: say why a laptop is Not compliant — the rules it fails, from its MDM — and whether the MDM''s answer has reached Entra ID'
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2547
sprint: sajrxtp
comments:
- id: 01M9SW6BEMVN38J18VMC6N4NSW
  author: Steve Vine
  at: 2026-12-14T08:55:00.819907Z
  text: |-
    Tried on the real Intune, 14 Dec, through a separate unapproved production feed ("Compliance reasons (test, don't approve)"), previewed only. DeviceManagementConfiguration.Read.All is granted and works.

    WHAT WORKS (all v1.0, items "value")
    1. /v1.0/deviceManagement/deviceCompliancePolicySettingStateSummaries: 38 settings, each with platformType and how many devices are compliant, non-compliant, in error, not applicable. Use "id" in the next path. "settingName" is empty.
    2. .../deviceCompliancePolicySettingStateSummaries/{id}/deviceComplianceSettingStates: every device's result for one setting: deviceId (the Intune device ID), deviceName, setting, settingName, state, complianceGracePeriodExpirationDateTime.
    3. /v1.0/deviceManagement/managedDevices/{id}/deviceCompliancePolicyStates: each policy's state for one device (displayName, state, settingCount). settingStates did not come back inline.

    So one list per setting (38 reads or fewer, plus paging) gives every device's reasons, instead of 1,191 reads, one per device.

    WHAT TO ALLOW FOR
    - "error" matters as much as "nonCompliant". MP-11011 passes all six all-platform and Windows settings that had failures, but its "Windows Compliance" policy state is "error" and the device is noncompliant. Reading only "nonCompliant" would give it no reason. Word it differently: "Firewall: Intune couldn't check it".
    - A device in error can still be compliant: Microsoft keeps its last state for up to 7 days, then marks it not compliant. MP-51954 and MP-17621 have a firewall error and read Compliant. Show reasons only on a Not compliant device.
    - Names are codes, such as Windows10CompliancePolicy.BitLockerEnabled, never friendly names. Readable wording has to come from configuration (ADR 0147 §9).
    - The same device and setting can appear twice (MP-11011 did for the three default settings): remove repeats.
    - DefaultDeviceCompliancePolicy.RequireRemainContact is "hasn't checked in": 222 devices.
    - Throttling is real: Graph refused two of seven previews made within about 20 minutes, even at 50 requests a minute.

    DEVICES FAILING EACH RULE (Windows and all-platform): hasn't checked in 222; BitLocker 15; Secure Boot 13; no policy assigned 12; user doesn't exist 9; antivirus 3 (and 9 in error); firewall 0 (and 289 in error). A device can be in more than one.
- id: 01M9SWHTQP1YZTSYAZX36MS1AH
  author: Steve Vine
  at: 2026-12-14T09:01:16.918331Z
  text: |-
    Correction to the comment above (14 Dec). MP-11011's failing check is the TPM, not the firewall. Steve read it in Intune: "Trusted Platform Module (TPM)", state Error, details 2016281112 (Remediation failed). So its reason should read "TPM: Intune couldn't check it".

    The table above left out rules with errors but no outright failures. The four rules with errors now: firewall 287 (289 half an hour ago), antivirus 9, encryption of data storage 9 (Windows10CompliancePolicy.StorageRequireEncryption), TPM 1 (Windows10CompliancePolicy.TpmRequired).

    For the build: choose settings where either nonCompliantDeviceCount or errorDeviceCount is above 0. Filtering on non-compliant alone misses MP-11011. The state details (the error code and its words) show in the Intune admin centre, but they aren't among the documented fields of the per-setting list.

    A good test on production after release: MP-11011 shows the TPM reason.
- id: 01M9SZTEYC356VANZPXQCNQ60G
  author: Steve Vine
  at: 2026-12-14T09:58:25.483823Z
  text: |-
    Pre-UAT, 14 Dec 2026. Staging e3984062c (PR #2538), Browser smoke 43 of 43 passed. E2E Test Company, as E2E Admin A, against the fake Intune and a new fake Jamf Pro. Not released.

    PASSED on staging (hover, and the device window for E2E-LT-22, E2E-LT-24 and E2E-MAC-02)
    - One reason: E2E-LT-21, "Fake Intune says not compliant: Firewall".
    - Several: E2E-LT-22, Minimum OS version, Firewall, Microsoft Defender Antimalware.
    - A rule the MDM couldn't check: E2E-LT-24, "Firewall couldn't be checked".
    - No reason given: E2E-LT-23 and E2E-MAC-05.
    - Not registered: E2E-MAC-02, "Fake Jamf Pro says compliant, but Entra ID doesn't have that yet. Not registered with Entra ID".
    - Reasons from Jamf Pro groups: E2E-MAC-04, "FileVault off, macOS too old".
    - Compliant laptops show no reason (E2E-LT-01, E2E-LT-25).
    - "Why not compliant" filter: Firewall gives E2E-LT-21 and E2E-LT-22 only.
    - Polaris gives the same reasons.
    - CHB-38 runs and exports on the new version.

    COULDN'T CHECK on staging
    Only Entra ID turns the pill red, and staging's Entra ID holds real people's devices, so no fake laptop may be tied to one. Every fake laptop therefore reads Unknown, with its reasons on hover. Three things can't show there:
    - The red pill with its reasons.
    - "Entra ID doesn't have that yet" with the date it was last sent, and a Mac joined to the right one of several Entra ID records (E2E-MAC-01, E2E-MAC-03). These, and the red pill, were seen in a browser on a local copy of Compass.
    - A reason beside a laptop in CHB-38 and its export. This is covered by automated tests only.

    NOT PROVEN on a real account
    - Intune: the two reads are proven by the previews in the comments above, but the finished feed hasn't run against it.
    - Jamf Pro: nothing is proven. Its registrations and group membership were built from its documents.

    FOR STEVE, after a release (nothing on production has changed)
    1. Jamf Pro: a smart group per rule, named "Not compliant: <rule>", such as "Not compliant: FileVault off". The feed's API account needs Read Device Compliance Information and to be able to read computers and their groups.
    2. Production's Intune and Jamf Pro feeds need the new settings, then approval on screen.
    3. First thing to look at: MP-11011 should read "TPM couldn't be checked".

    INTUNE FEED, added to its managed-devices read ("match"; put /v1.0 before both paths if the feed's other paths have it):
    {"path": "/deviceManagement/deviceCompliancePolicySettingStateSummaries", "items": "value", "choose": {"where": [{"field": "platformType", "in": ["all", "allPlatforms", "windows10AndLater"]}]}, "then": {"path": "/deviceManagement/deviceCompliancePolicySettingStateSummaries/{id}/deviceComplianceSettingStates", "items": "value", "as": "rule", "choose": {"where": [{"field": "state", "in": ["nonCompliant", "error"]}]}}, "on": "id", "key": "deviceId", "as": "states", "every": true, "on_forbidden": "skip"}
    Mapping, failed_rules:
    {"from": "states", "fields": {"name": {"from": "setting", "map": {"Windows10CompliancePolicy.BitLockerEnabled": "BitLocker", "Windows10CompliancePolicy.StorageRequireEncryption": "Encryption of data storage on device", "Windows10CompliancePolicy.TpmRequired": "TPM", "DefaultDeviceCompliancePolicy.RequireRemainContact": "Hasn't checked in"}}, "unchecked": {"from": "state", "map": {"error": "true"}, "default": "false"}, "grace_until": {"from": "complianceGracePeriodExpirationDateTime", "date": "iso"}}}
    Only codes confirmed on the real tenant are named here. Firewall, antivirus, Secure Boot, "no policy assigned" and "user doesn't exist" need their exact codes from a preview; until then they show as the code.

    JAMF PRO FEED: add GROUP_MEMBERSHIPS to the sections it reads. Mapping:
    failed_rules: {"from": "groupMemberships", "fields": {"name": {"from": "groupName", "extract": "^Not compliant: (.+)"}}}
    registrations: {"from": "compliance.complianceVendorDeviceInformation.registrations", "fields": {"id": {"from": "entraDeviceId"}, "last_sent": {"from": "lastSynced", "date": "iso"}}}

    The fake feed still uses version 1 of Jamf Pro's inventory read, which is deprecated. Moving to version 4 wasn't done.

    Two Done-whens are left open: production's feeds, and a staging laptop for every case (all are loaded, but the cases above can't show).

    Screenshots: ~/compass-uat/sajrxtp/COM-2547/ (staging-* and local-*).
- id: 01M9SZVXQ93YDTFGHBK0FWY0QT
  author: Steve Vine
  at: 2026-12-14T09:59:13.385522Z
  text: |-
    The Intune codes that were still missing from the feed's mapping. All were seen on the real tenant in the 14 Dec previews, so no new preview is needed for them:
    - Windows10CompliancePolicy.ActiveFirewallRequired: Firewall
    - Windows10CompliancePolicy.AntivirusRequired: Antivirus
    - Windows10CompliancePolicy.SecureBootEnabled: Secure Boot
    - DefaultDeviceCompliancePolicy.RequireDeviceCompliancePolicyAssigned: No compliance policy assigned
    - DefaultDeviceCompliancePolicy.RequireUserExistence: User doesn't exist
    With the four already in the mapping (BitLockerEnabled, StorageRequireEncryption, TpmRequired, RequireRemainContact), that covers every Windows and all-platform rule that had a device failing or in error on 14 Dec. A rule that starts failing later shows as its code until it's added.

    Checked on staging e3984062c through Polaris, 14 Dec: E2E-LT-21 to 25 and E2E-MAC-02, 04 and 05 read as the pre-UAT comment says.

    Not covered: a laptop that Entra ID calls not compliant and that isn't in any MDM gets no explanation. On production that was 368 of 521 not compliant devices not in Intune on 14 Dec (that count includes Macs, some of which are in Jamf Pro).
- id: 01M9T72JBAQSR3FR58DPQJ733A
  author: Steve Vine
  at: 2026-12-14T12:05:11.145823Z
  text: |-
    14 Dec (testing session): Intune's reasons proven on the real account, production v0.47.0.

    - The run that started at 11:34 applied with no errors: 1,192 laptops read.
    - MP-11011 reads "TPM couldn't be checked".
    - 523 devices are Not compliant. The list gives 200 at a time; of those, 55 are in Intune and 53 show a reason.
      - Hasn't checked in 48, Secure Boot 3, Firewall couldn't be checked 2, and one each of TPM couldn't be checked, No compliance policy assigned, User doesn't exist, Antivirus, BitLocker, and Encryption of data storage couldn't be checked. A laptop can have more than one.
    - Two in Intune give no reason: MP-08617 (last seen 19 May) and MP-27121 (last seen 2 Feb).
    - The other 145 aren't in Intune, so Intune has nothing to say about them.
    - CHB-38 still shows the old wording, "Intune · Devices gives no reason", until it next runs.

    Still to prove on a real account: Jamf Pro's reasons, which need the smart groups and extra read permissions.
assignee: steve
label:
- feature
priority: medium
task_status: done
---
Steve, 14 Dec 2026, looking at MP-11011 on production: "when a device is marked non-compliant, does Entra ID provide the reason why?" It doesn't: it holds yes or no. The reason is in the MDM. Steve's wider goal is to sync Jamf Pro's status to Entra ID so Conditional Access policies can be used with Macs.

About 500 laptops read Not compliant on 13 Dec.

## What people see
- **Hover on Not compliant** lists what fails, in the MDM's own words: "Not compliant: Minimum OS version, Firewall (Intune)". Where the MDM gives no reason it says so: "Entra ID says not compliant. Jamf Pro gives no reason."
- **The device window** has the full list, with which MDM said it and when it last saw the laptop.
- **Where the MDM and Entra ID differ**, hover and window say so: "Jamf Pro says compliant, but Entra ID doesn't have that yet", with when the MDM last sent it, or "Not registered with Entra ID". The pill doesn't change: only Entra ID decides it (COM-2546).
- **Filter by reason**, so "which laptops fail the firewall rule?" has an answer.
- **"Workstations meet device policy" (CHB-38)** gives the reason beside each laptop it fails. What passes and fails doesn't change.
- Polaris and the export give the same.

## Where the reasons come from

**Intune**: Microsoft Graph gives each compliance setting's result for each device. Documented: `/deviceManagement/deviceCompliancePolicySettingStateSummaries/{id}/deviceComplianceSettingStates` (setting, setting name, device name, state), least permission `DeviceManagementConfiguration.Read.All`. Steve would grant it if our app doesn't have it.

**Jamf Pro**: its compliance answer has no reason field. A Mac is compliant when it's in the one smart group chosen as the compliance group, so Jamf Pro knows only in or out. To get reasons:
- **Recommended:** Steve adds one smart group per rule in Jamf Pro, such as "Not compliant: FileVault off". The feed reads which of them each Mac is in, and configuration says which groups are reasons.
- **Not recommended:** Compass working it out from the Mac's details. That's a second copy of the policy, which would drift from the real one.

**Whether it reached Entra ID**: Jamf Pro's compliance answer, which our feed already reads, also documents each registration's Entra ID device ID, its state, when it last changed and when it last synced.

## Check first, against the real accounts
- [x] Which Intune read gives the reasons most cheaply for about 1,200 devices. The feed already makes one follow-on read per device (installed apps), at 50 a minute.
- [ ] What Jamf Pro really returns for registrations on our Macs, and what it returns for a Mac that isn't registered.
- [ ] That Jamf Pro's inventory read gives smart group membership, with which section and permission. Version 1 of that read was deprecated on 30 June 2025; version 4 replaces it. Moving to it may belong here.

## Done when
- [x] The Devices area can take the rules a device fails, and its registration in the directory (ID, last synced), from any feed.
- [x] Hover, window, filter, CHB-38, Polaris and the export show the reasons.
- [x] A device that becomes compliant loses its reasons at the next read. A source that can't say keeps none.
- [x] Compliant devices never show reasons. A setting the MDM marks not applicable, or in its grace period, isn't a reason.
- [ ] The Intune and Jamf Pro feeds are changed on staging first, then production, and approved by Steve.
- [x] Jamf Pro's Entra ID device ID joins a Mac to its Entra ID record exactly.
- [x] Amendment to ADR 0195.
- [x] Tests for one reason, several, none given, an MDM that differs from Entra ID, not registered, and several registrations.
- [ ] Staging: an E2E laptop for each case.

## What production shows now (14 Dec)
- **No Mac is compliant in Entra ID.** Every Entra ID record named MAC-… says not compliant. Jamf Pro calls 8 of the 10 Macs in a feed preview compliant, and gives no answer for the other 2 (19 in all). So nothing seems to be reaching Entra ID for any Mac.
- **Several records for one name:** Entra ID has three for MAC-00006 and two for MAC-00001, and none is joined to its Jamf Pro record. MAC-00016 and MAC-00019 have none by name.
- The Jamf Pro feed doesn't send an Entra ID device ID today, so Macs join by name or not at all.

## Notes
- On the chain: a migration and an API change.
- ADR 0147 §9: no code may name a service. Reasons and registrations are general slots; which groups count as reasons is configuration. Anything the feed language can't express becomes a general capability.
- Setting up the Jamf Pro to Entra ID connection itself is Steve's, outside Compass. This task shows whether it's working.
