---
id: 01M9EF3KM2BCFJY5PS97KBGT3W
created: 2026-12-09T22:34:40.642791Z
updated: 2026-12-14T11:29:52.43573Z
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
- id: 01M9JJNNV8AAJ48DNSPTSGB17E
  author: Steve Vine
  at: 2026-12-11T12:53:56.200331Z
  text: |-
    11 Dec 12:50: Steve approved Automox · Devices. The first run was applied: 1,115 new, 18 groups followed, no problems.

    **Joins**
    1,097 of 1,115 (98%) joined an existing Entra ID / Intune row by serial number. 18 stand alone:
    - **MP-13560**: its serial (8GFKQK4) is on TWO Entra/Intune rows for the same laptop (a stale September enrolment and the current one), so no certain join. **No "Same device as…?" suggestion is offered**, because three rows share the name. Gap: a serial shared by several rows should still suggest.
    - **MP-95865**: a second Automox record for the same machine (defaultuser0, re-imaged; same serial as the joined row). Suggestion offered; merge.
    - **MP-24144**: an Automox ghost record with no serial and no check-in. Suggestion offered; merge or remove it in Automox.
    - **Macs MAC-00001/04/05/06/16/19**: Entra's Mac records carry no serial and several names are duplicated in Entra, so there's no certain join. Jamf (COM-2532) gives serials.
    - **COFFEESTATION and MPWXBMS**: kiosk / building-management PCs, genuinely not in Entra or Intune.
    - **MP-38147, MP-69489, MP-73065, MP-74802, MP-93009, MPB-08033, MPB-19223**: serials found in no Entra/Intune row. Last check-ins Oct–Nov, so probably rebuilt or renamed. Clean up in Automox.

    **Suggestions to answer**
    - MP-40738 and MP-69794 are each two different laptops sharing a name, with different serials. Answer "Not the same".

    **Coverage: workstations NOT in Automox, seen since 1 Nov (~38)**
    - In Intune, named users, active this month (15), missing the Automox agent: MP-02006, MP-02648, MP-13610, MP-16450, MP-22070, MP-53388, MP-58622, MP-62651, MP-63159, MP-66086, MP-76450, MP-76529, MP-77699, MP-86423, MP-94699.
    - Entra only (not managed): MP-0988, MP-08008, MP-13301, MP-23015, MP-29936, MP-3351, MP-40737, MP-64515, MP-76637, EdsLaptop, DESKTOP-EO4P051, DESKTOP-QGGF7KT, plus Entra Mac records.
    - Caveat: this covers every MP-/MAC-/DESKTOP- name; other names were cut off by the 200-row list limit.

    SentinelOne · Devices is still waiting for approval.
- id: 01M9JK4CHGCBHS8GARPHEKV922
  author: Steve Vine
  at: 2026-12-11T13:01:58.192247Z
  text: |-
    SentinelOne · Devices — first production run, 11 Dec 12:58 UTC (approved by Steve).

    Applied: 1,008 new, all mapped, no problems.

    Joins: 1,003 of 1,008 (99.5%) joined existing devices by serial. 5 stand alone:
    - DESKTOP-89EUFHF — user "IT", VM-style serial; not in Entra/Intune/Automox. Protected.
    - MP-13560 — serial 8GFKQK4 is on two Entra/Intune rows, so no certain join and no suggestion (same gap as the Automox run).
    - MP-65857 (Jamiah-Tabor, GRRQ614) — agent NOT active, last seen 7 Dec; in no other source.
    - MP-83442 (Najee-Jean-Baptiste, H5QV814) — agent NOT active, 11 Dec; has a same-name suggestion.
    - MP-95865 (FCY4PL3) — serial is on two rows because the Automox re-image duplicate isn't merged yet; merge that and S1 joins. Agent NOT active.

    S1 joined the Automox-only machines that Entra doesn't know: COFFEESTATION, MPWXBMS, MAC-00001/06/16/19, MP-38147, MP-73065, MP-93009. Agent not active on MAC-00001, MAC-00016, MP-38147, MP-73065, MP-93009.

    Workstations NOT in SentinelOne: 567 in all, mostly stale Entra-only records. Seen by an agent or Entra in the last week, with a named user (possible EDR gap):
    MP-14910 (VictoriaDadson, 11 Dec), MP-62572 (MatthewMullen, 11 Dec), MP-96194 (VickyTyler, 11 Dec), MP-10819 (ValRiley, 10 Dec), MP-35978 (Processing, 10 Dec), MP-66787 (ValeriePogue, 10 Dec), MP-69600 (Processing, 10 Dec), MP-76450 (KimberlyCharles, 10 Dec — not in Automox either), MP-82787 (LivDavies, 10 Dec), MP-29198 (S.Pitcher, 9 Dec), MP-47212 (SiannaHaywood, 9 Dec), MP-81700 (G.Williams, 9 Dec), MP-32805 (Paul, 8 Dec), MP-70084 (LorraineElliott, 8 Dec), MP-11136 (HayleyHuxley, 7 Dec), MP-76644 (RhoddArnold, 6 Dec), MP-50823 (Processing, 4 Dec), MP-7381 (Processing, 2 Dec).
    Entra-only, unmanaged, signed in this week: MP-76637 (11 Dec), MP-40737 (9 Dec), MP-3351 (2 Dec), MP-64515 (1 Dec).

    Open question: is that ~18 a real gap, or does the feed miss them? It reads /agents with machineTypes=desktop,laptop over whatever sites the API token can see. A machine typed otherwise, or in a site the token can't see, would be missed. Steve to look up MP-62572 or MP-96194 in the S1 console. If it's there, check its machine type and site, and I'll widen the read (which needs re-approval).
- id: 01M9K11211NA3KHKACAQAMB9FX
  author: Steve Vine
  at: 2026-12-11T17:04:49.184928Z
  text: |-
    11 Dec ~17:20 (testing session, at Steve's request): Automox · Devices now reads each device's packages. It's waiting for Steve's approval.
    - **Reads:** the same 18 workstation groups, then each group's devices, then per device /servers/{id}/packages, attached as packages (on 403, skip).
      - Paced at 120 requests a minute, with retry. max_follow is 3,000, enough for about 1,133 follow-on reads.
      - A full run should take about 10 minutes.
    - **Mapping:** everything as before, plus two summaries over packages that are critical or high and not installed:
      - Critical or high missing: a count.
      - Oldest missing patch: the earliest create_time, which is when Automox first saw the package missing.
    - **Preview:** a sample of 4 of the 18 groups, 21 devices, 21 mapped, no problems, 21 updated.
      - MAC-00004: 1 critical/high missing, oldest 17 Aug.
      - MAC-00015 and MAC-00018: 1 each, oldest 2 Dec.
      - mac-00005.local: 1, oldest 27 Jul.
      - MAC-00011: 3 pending, none critical/high, so 0 and no date.

    Once it's approved and has run, "Workstations are patched" (CHB-41) can judge laptops with pending patches instead of saying Couldn't tell.

    Still open on this task: Steve's answers to the Same-device suggestions.
    - MP-24144: Automox ghost record.
    - MP-40738 and MP-69794: Not the same.
    - MP-83442: two SentinelOne records with one serial.
    - Also open: the SentinelOne console lookup of MP-62572 / MP-96194.
- id: 01M9K2DC7FCG4HQQTJVKEFRR06
  author: Steve Vine
  at: 2026-12-11T17:29:01.423215Z
  text: |-
    11 Dec 17:07–~17:27: the first run with the packages read applied (approved by Steve).
    - 1,115 items, 1,115 mapped, 1,115 updated, 1,133 follow-on reads (18 groups + 1,115 packages), no problems, nothing gone. It took about 20 minutes at 120 a minute, because a laptop's package list can run to several pages.
    - **CHB-41 "Workstations are patched"** ran at 17:27:
      - 90 of 1,078 workstations fail, each with its count and date, e.g. "MP-14359: 5 critical or high patches missing since 13 Oct" and "MAC-00001: 2 since 10 Nov".
      - 55 couldn't be told, because no source counts their patches (not in Automox).
      - No gap was raised, because VUM.1 isn't assessed.
    - Many failing laptops were last seen in Sep–Oct, so they're stale but inside the 90-day scope. Examples: MP-06286 (19 Sep), MP-14408 (19 Sep), MP-23995 (4 Oct).
    - MP-45277 has had 3 missing since 9 Jun and was last seen 28 Nov. MP-37794 has had 4 since 11 Aug.

    The third Done-when is now ticked. The second, answering the suggestions, is Steve's:
    - MP-24144: Automox ghost record.
    - MP-40738 and MP-69794: Not the same.
    - MP-83442: two SentinelOne records with one serial.
    - Also open: the SentinelOne console lookup of MP-62572 / MP-96194.
- id: 01M9K3A7KYNKSK1HRM7JF085EB
  author: Steve Vine
  at: 2026-12-11T17:44:46.974306Z
  text: |-
    11 Dec ~17:40 (testing session, at Steve's request): Automox · Devices mapping aligned with servers. It's waiting for Steve's approval.

    **Why.** On MAC-00001, Missing patches read 0 (Automox's pending_patches, which counts only patches a policy will install) while Critical or high missing read 2 (from the package list). So the column and CHB-41 disagreed.

    **Change:**
    - Missing patches now counts packages not installed and not ignored.
    - Critical or high missing and Oldest missing patch also skip packages ignored in Automox, as the servers' Vulnerabilities feed treats ignored as accepted.
    - Reads are unchanged.

    **Preview** (4 of 18 groups, 21 devices): 21 mapped, no problems.
    - The shown values match the previous run, e.g. MAC-00011 3/0, MAC-00004 1/1, mac-00005.local 8/1. So the ignored field is present, and none of those Macs has an ignored package.

    **Also found on MAC-00001:**
    - Automox last heard from it on 12 Nov, while Jamf and SentinelOne saw it today, so its Automox agent isn't checking in. Its SentinelOne agent is also not active.
    - The two Entra-only MAC-00001 rows (last seen 25 Nov and 10 Mar) carry no serial and can't join. The 25 Nov one may be the same Mac before upgrading; merge it if confirmed.
- id: 01M9N37D1SS0HRJ6540K5ZFSXT
  author: Steve Vine
  at: 2026-12-12T12:21:43.09688Z
  text: |-
    12 Dec (testing session): where this stands on production.

    **Changed since the last comment**
    - SentinelOne · Devices: Protected no longer comes from isActive, which is true only while the laptop is online. It now uses the agent's operational state ("na" is normal; anything else, or decommissioned or uninstalled, is No). "Agent state" and "Online when read" show as facts. Approved by Steve and run at 11:19: 1,009 read, no problems. "Workstations run EDR" went from 589 to 163 of 1,133 failing.
    - SentinelOne · Devices now runs every six hours instead of daily.
    - Automox · Devices: the aligned mapping from 11 Dec ~17:40 was approved and ran at 17:49: 1,114 read, no problems.

    **Suggestions (the one open Done-when)**
    - MP-24144: cleared. The Automox ghost record has gone from Automox, so nothing is suggested.
    - MP-40738 and MP-69794: each is two laptops in use with different serial numbers. Answer "Not the same".
    - MP-83442: both rows have serial H5QV814, so it's one laptop with two SentinelOne records. Merge. The older record still reports 1 active threat, so check it in SentinelOne.

    **Still unanswered:** whether the laptops that aren't in SentinelOne really have no agent, or the feed can't see them. Look up MP-62572 or MP-96194 in its console.

    Later changes to these feeds belong to COM-2539 and COM-2540, not here.
- id: 01M9T51X69966NSVCHJBXETYE6
  author: Steve Vine
  at: 2026-12-14T11:29:52.329592Z
  text: |-
    14 Dec (testing session): the last open Done-when, reviewing the suggestions, is finished.
    - MP-40738 and MP-69794: Steve confirmed each is two different laptops. Both marked "Not the same" on production.
    - MP-83442: Steve confirmed it's one laptop. The two rows are merged on production. They were apart because SentinelOne's API sent two records for serial H5QV814 and Compass never joins two records from one source; COM-2550 fixes that.
    - MP-24144: cleared itself earlier.
    - MP-93086 (not part of this task): probably a stale Entra ID record. Left for Steve to clear up in Entra ID, not merged.

    Moved to Review at Steve's request.

    Still worth a look in the SentinelOne console, but not holding this up: whether MP-62572 or MP-96194 is there. Both still read No EDR on 14 Dec. If either is, the feed misses some laptops and needs widening.
assignee: steve
label:
- feature
priority: medium
task_status: review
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
- [x] Both feeds previewed on production, with counts matching each console's workstation count (± devices excluded by design), and approved by Steve.
- [ ] Their first runs join to Intune and Entra ID rows by serial number or name; any suggestions are reviewed.
- [x] The Automox feed gains critical/high counts and oldest missing date after the mapping-language task.
- [x] Pre-UAT on staging uses the test device sources; production checked after release.

## Notes
- **Independent** (configuration only). Blocked by the Devices feed area reaching production; step 3 by the mapping-language task.
- The feed filters can't yet say "not" (8 Dec note). "Every group except Windows Servers" may need listing the workstation groups by name.
