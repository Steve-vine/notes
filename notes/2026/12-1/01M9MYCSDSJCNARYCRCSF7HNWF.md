---
id: 01M9MYCSDSJCNARYCRCSF7HNWF
created: 2026-12-12T10:57:16.72909Z
updated: 2026-12-12T10:57:30.198065Z
type: task
title: 'Inventory ▸ Devices: Managed means managed by an MDM — a device no MDM feed has (only in Entra ID, Automox or EDR) is Unmanaged, in the list, the device window and the "Workstations are managed" check'
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2540
sprint: sajrxtp
assignee: steve
label:
- improvement
priority: medium
task_status: todo
---
Decided by Steve, 12 Dec 2026: "Managed should mean it's managed by an MDM, therefore something that shows up in Entra or Automox without being in Intune or Jamf would be Unmanaged."

## Today
Managed is green when every source that answers says yes. Entra ID's own flag counts, and so does simply being in Automox. So a laptop with the patching agent but no MDM reads Managed, one only SentinelOne sees reads "Doesn't say", and a Mac that Jamf manages reads Disagree because Entra ID says no. The check is looser still: any one yes passes.

## What people see after this
- **Green "Managed":** an MDM feed has the device now and says it manages it.
- **Red "Unmanaged":** everything else, including devices only Entra ID, Automox or SentinelOne knows.
- No "Unknown" in this column for a company with an MDM feed.
- **Disagree** only when two MDM feeds give different answers.
- **The device window** says why: "Yes", badged with the MDM, or "No · not in Intune or Jamf Pro", naming the company's MDM feeds. Entra ID's own flag stays with the Entra ID facts, labelled "Managed, as Entra ID has it", and no longer sets the window's Managed pill.
- **"Workstations are managed" (CHB-37)** uses the same answer as the column. It passes only if an MDM feed says it manages the device.

## How Compass knows which sources are MDMs
**The Devices feeds that answer "Managed".** No service is named in code (ADR 0147 §9). A company that changes MDM maps Managed in the new feed, and nothing else changes.
- Entra ID is never an MDM here: it repeats what the MDM told it.
- A device gone from its MDM's feed is Unmanaged, even if other sources still see it.
- A company with no feed that answers Managed keeps today's rule (Entra ID's flag), so its whole fleet doesn't turn red.
- The wording of the Managed answer, where a feed is set up, changes to say it's for MDM feeds only: a patching or EDR agent leaves it empty.

## The Automox feed must stop answering Managed
On production the Automox · Devices feed sets Managed to yes for every device. That comes out of its mapping, previewed and **approved by Steve on screen**. COM-2539 changes the same feed, so do both in one approval. Until it's done, Automox still counts as an MDM. Check the staging Fake Automox feed too.

## Effect on production (12 Dec)
CHB-37 goes from 21 of 1,129 failing, 4 couldn't be told, to about **41 of 1,129 failing, none untold**. The 20 that change:
- **In Automox, no MDM (13):** COFFEESTATION, MP-38147, MP-39239, MP-47641, MP-69489, MP-73065, MP-74802, MP-93009, MP-93086, MP-95865, MPB-08033, MPB-19223, MPWXBMS.
- **SentinelOne only (4):** DESKTOP-89EUFHF, MP-65857, MP-83442, MP-95865 (a second row with the same serial number).
- **Entra ID only, flagged managed (3):** MP-29936, and the spare Entra ID records of MAC-00001 and MAC-00006, which merging would clear.

MAC-00032 and MAC-00033 go from Disagree to Managed.

## Done when
- [ ] The list, its Managed filter and sort, the device window, CHB-37 and Polaris all give the same answer, from one piece of code.
- [ ] CHB-37's description and failure wording say MDM: "Not in an MDM: not in Intune · Devices".
- [ ] Amendment to ADR 0195 (§4 what Managed means, §6 the check).
- [ ] Tests: MDM yes; MDM no; only Entra ID yes; only a patching feed; only EDR; gone from the MDM; MDM yes with Entra ID no; two MDMs that differ; a company with no MDM feed.
- [ ] Staging: an E2E device in Fake Intune is Managed; one only in Fake Automox or only in Entra ID is Unmanaged.
- [ ] Production, after release and the feed change: MAC-00032 is Managed, COFFEESTATION is Unmanaged, and CHB-37 fails about 41.

## Notes
- Expected to be independent: no migration, and the API's shape doesn't change.
- To check while building: whether Intune's device list includes devices it only knows through Defender for Endpoint and doesn't enrol. If so, the Intune feed's mapping should say no for those (configuration, not code).