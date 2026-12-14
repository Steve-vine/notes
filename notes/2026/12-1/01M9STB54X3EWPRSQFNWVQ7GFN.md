---
id: 01M9STB54X3EWPRSQFNWVQ7GFN
created: 2026-12-14T08:22:41.053585Z
updated: 2026-12-14T08:26:26.045687Z
type: task
title: 'Inventory ▸ Devices: say why a laptop is Not compliant — the rules it fails, from its MDM — and whether the MDM''s answer has reached Entra ID'
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2547
sprint: sajrxtp
assignee: steve
label:
- feature
priority: medium
task_status: active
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
- [ ] Which Intune read gives the reasons most cheaply for about 1,200 devices. The feed already makes one follow-on read per device (installed apps), at 50 a minute.
- [ ] What Jamf Pro really returns for registrations on our Macs, and what it returns for a Mac that isn't registered.
- [ ] That Jamf Pro's inventory read gives smart group membership, with which section and permission. Version 1 of that read was deprecated on 30 June 2025; version 4 replaces it. Moving to it may belong here.

## Done when
- [ ] The Devices area can take the rules a device fails, and its registration in the directory (ID, last synced), from any feed.
- [ ] Hover, window, filter, CHB-38, Polaris and the export show the reasons.
- [ ] A device that becomes compliant loses its reasons at the next read. A source that can't say keeps none.
- [ ] Compliant devices never show reasons. A setting the MDM marks not applicable, or in its grace period, isn't a reason.
- [ ] The Intune and Jamf Pro feeds are changed on staging first, then production, and approved by Steve.
- [ ] Jamf Pro's Entra ID device ID joins a Mac to its Entra ID record exactly.
- [ ] Amendment to ADR 0195.
- [ ] Tests for one reason, several, none given, an MDM that differs from Entra ID, not registered, and several registrations.
- [ ] Staging: an E2E laptop for each case.

## What production shows now (14 Dec)
- **No Mac is compliant in Entra ID.** Every Entra ID record named MAC-… says not compliant. Jamf Pro calls 8 of the 10 Macs in a feed preview compliant, and gives no answer for the other 2 (19 in all). So nothing seems to be reaching Entra ID for any Mac.
- **Several records for one name:** Entra ID has three for MAC-00006 and two for MAC-00001, and none is joined to its Jamf Pro record. MAC-00016 and MAC-00019 have none by name.
- The Jamf Pro feed doesn't send an Entra ID device ID today, so Macs join by name or not at all.

## Notes
- On the chain: a migration and an API change.
- ADR 0147 §9: no code may name a service. Reasons and registrations are general slots; which groups count as reasons is configuration. Anything the feed language can't express becomes a general capability.
- Setting up the Jamf Pro to Entra ID connection itself is Steve's, outside Compass. This task shows whether it's working.
