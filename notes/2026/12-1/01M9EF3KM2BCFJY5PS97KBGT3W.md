---
id: 01M9EF3KM2BCFJY5PS97KBGT3W
created: 2026-12-09T22:34:40.642791Z
updated: 2026-12-11T12:49:19.940926Z
type: task
title: 'Automox and SentinelOne: Devices feeds on the existing integrations (no new integration, no service code), adding patch state and EDR state to each workstation'
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2504
sprint: sajrxtp
blocked_by:
- 01M9EF16RJN4NJZ6FHV49FJKT3
- 01M9EF1W9Q836FVVPPXFTREQ4T
comments:
- id: 01M9G6THESR2WTCXENP9978983
  author: Steve Vine
  at: 2026-12-10T14:48:23.768945Z
  text: 'Note from COM-2510 (staging pre-UAT, 10 Dec): the Automox Devices feed must NOT map Automox''s `compliant` into the Compliant slot. Automox''s compliant is its patch policy; Compliant means device policy (ADR 0195 §4, §6), which Intune answers. A missing patch is already counted in Missing patches / Critical or high missing. Mapping it made Compliant read "Disagree" on every laptop with a pending patch. Staging''s fake Automox feed has had it removed.'
- id: 01M9GFMEXEVFF9E7BJG33AAZZ2
  author: Steve Vine
  at: 2026-12-10T17:22:21.742452Z
  text: 'For production''s Automox Devices feed, as on staging (10 Dec): besides leaving Automox''s `compliant` unmapped, follow /servers/{id}/packages with attach_as packages and map critical_high_missing = summarise count over packages where severity in [critical, high] and installed = false, and oldest_missing_patch = summarise earliest create_time with the same conditions. Without these, "Workstations are patched" can only say Couldn''t tell for a laptop with pending patches. Mind max_follow (one packages read per device).'
- id: 01M9JJD77GTHFDHT4KYWMXDTBE
  author: Steve Vine
  at: 2026-12-11T12:49:19.088622Z
  text: |-
    11 Dec: both Devices feeds are set up on production through Polaris and waiting for Steve's approval. Both existing accounts already read devices, so no new keys were needed.

    **SentinelOne · Devices**
    - Read /agents?machineTypes=desktop,laptop (data, cursor paging).
    - Map: id, computerName, serialNumber, osName/osRevision, lastLoggedInUserName, registeredAt → first seen, lastActiveDate → last seen, isActive → Protected, activeThreats, agentVersion.
    - `encryptedApplications` deliberately not mapped: Intune and Jamf answer Encrypted.
    - Daily, closes by missing.
    - Preview: 1,008 read, 1,008 mapped, 0 problems. MAC-00001's agent is not active (Protected = no).

    **Automox · Devices**
    - Read /servergroups, choosing the 18 non-server groups by name, then /servers?groupId={id} as group.
    - Excluded server groups: Windows Servers, Linux Servers, Twingate Connectors, Windows Domain Controllers, Windows Server Test Group, Linux_ATL, Linux_Dev_Group_1, Linux_Prod_Group_1/DB/OA/Sip/Web, DR-Test-Grp and Citrix (~96 devices).
    - Map: id, display_name, serial, OS (os_name extract, else os_family), os_version, IPs, last_logged_in_user, create_time → first seen, last_refresh_time → last seen, Managed = yes, pending_patches → Missing patches, needs_reboot, agent_version, fact "Automox group".
    - Automox's `compliant` is NOT mapped (see the 10 Dec comment).
    - Daily, closes by missing.
    - Preview: 1,115 read, 1,115 mapped, 0 problems. The default (unnamed) group's 2 devices aren't included. A new workstation group in Automox must be added to the list by name.
    - Critical/high missing and oldest missing patch (a per-device packages follow-on, ~1,115 reads) wait on COM-2531's pacing, so they don't repeat Intune's throttling failure.
assignee: steve
label:
- feature
priority: medium
task_status: active
---
ADR 0195 §5. Steve, 9 Dec: review the Automox and SentinelOne integrations. Can they discover devices without a code change, and do they need a separate devices integration? Then adapt them to add context.

## The review (9 Dec, from the integrations' settings and the services' published APIs)
- **Use the existing integrations.** A Collection integration is the connection to the service, and feeds hang off it. One integration already feeds several areas. A separate "devices" integration would only be a second key for the same console. Both accounts already read devices: Automox's server feed reads them, and SentinelOne's account reads endpoints.
- **SentinelOne needs no code** beyond the Devices area:
  - The agents list is paged by cursor, which the integration already declares.
  - Every field needed is on the agent itself: computer name, serial number, OS, machine type, agent version, active, infected and active threats, last active, last logged-in user.
- **Automox needs no code** for the device list:
  - It gives name, serial number, OS and version, agent version, last check-in, pending patch count and needs restart.
  - The group name comes from a parent read, as the server feed does now.
  - **Critical/high counts and the oldest missing patch** are a summary of each device's packages. They need the mapping-language task, which is general, not Automox code. Until then the feed maps Automox's own pending count.
- **Automox's server vulnerabilities feed is unchanged.** Workstation patches don't go to Vulnerabilities (ADR 0195 §6).

## Steps (once the Devices area is on production; Claude via Polaris/MCP, Steve approves)
1. **SentinelOne · Endpoints** → Devices.
   - Read the agents, choosing machine types desktop and laptop. Servers are covered by the server agent, but an option is to include them too, which shows a server missing EDR. Decide at preview.
   - Map: id; computerName; serialNumber; osName and osRevision; lastLoggedInUserName → primary user; lastActiveDate → last seen; registeredAt → first seen; isActive → Protected; activeThreats → Active threats; agentVersion.
   - Daily; closes by missing from a complete read.
2. **Automox · Workstations** → Devices.
   - Read device groups except Windows Servers, then each group's devices.
   - Map: id; name; serial_number; os_name and os_version; last check-in → last seen; pending_patches → Missing patches; needs_reboot → Needs restart; agent_version.
   - Daily.
3. After the mapping-language task:
   - add a follow-on to each device's packages, attached to the device;
   - map Critical or high missing (count where not installed and severity critical/high) and Oldest missing patch (earliest date where the same holds).
4. Preview each one, compare the device counts with each console, and Steve approves on screen.

## Done when
- [ ] Both feeds previewed on production, with counts matching each console's workstation count (± devices excluded by design), and approved by Steve.
- [ ] Their first runs join to Intune and Entra ID rows by serial number or name; any suggestions are reviewed.
- [ ] The Automox feed gains critical/high counts and oldest missing date after the mapping-language task.
- [ ] Pre-UAT on staging uses the test device sources; production checked after release.

## Notes
- **Independent** (configuration only). Blocked by the Devices feed area reaching production; step 3 by the mapping-language task.
- The feed filters can't yet say "not" (8 Dec note). "Every group except Windows Servers" may need listing the workstation groups by name.
