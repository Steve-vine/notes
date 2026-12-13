---
id: 01M9MYCSDSJCNARYCRCSF7HNWF
created: 2026-12-12T10:57:16.72909Z
updated: 2026-12-13T08:44:20.833303Z
type: task
title: 'Inventory ▸ Devices: Managed means managed by an MDM — a device no MDM feed has (only in Entra ID, Automox or EDR) is Unmanaged, in the list, the device window and the "Workstations are managed" check'
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2540
sprint: sajrxtp
blocked_by:
- 01M9N31D1PY4WZCBTABB1ACEMM
comments:
- id: 01M9N9NZ7KJFAYQTV4BAKCH04N
  author: Steve Vine
  at: 2026-12-12T14:14:31.923425Z
  text: |-
    Built and merged: PR #2532 (e50179765), all checks green. Not on staging yet: it deploys with the other four.

    What's there:
    - Managed means managed by an MDM. A company's MDMs are its Devices feeds that answer Managed; no service is named in code. A device none of them has is Unmanaged, whatever else sees it.
    - Disagree shows only where two MDMs differ and both answers still count.
    - Entra ID's flag no longer counts, unless the company has no feed that answers Managed. It's in the device window's Entra ID section as "Managed, as Entra ID has it".
    - The window and the hover say why: "not in Intune or Jamf Pro", naming the company's MDM feeds.
    - "Workstations are managed" (CHB-37) gives the same answer: "Not in an MDM: not in Intune · Devices", or when the MDM last saw it. It names only the MDMs that cover the device's operating system.

    Decided while building:
    - If an MDM has the device but doesn't say whether it manages it, it reads Unmanaged.
    - A feed that's switched off still counts as an MDM while it has devices. Its answers grow old as normal.

    Not checked: whether Intune's device list includes devices it only knows through Defender for Endpoint. Production's Intune feed would have to say no for those; worth a look when the Automox feed is changed.

    For production after a release: the Automox Devices feed must stop answering Managed, and you approve that on screen. Until then Automox counts as an MDM.
- id: 01M9NDQTXVGM2DZ6AFQASAYS42
  author: Steve Vine
  at: 2026-12-12T15:25:27.355782Z
  text: |-
    Claude's pre-UAT pass on staging ab07215f8 (E2E Test Company, as E2E Admin A): **Passed**.
    - A device in Fake Intune is Managed. One only in Fake SentinelOne (the second E2E-LT-09) or only in Entra ID is Unmanaged, and the hover says "Not in an MDM: not in Fake Intune".
    - Before the Fake Automox feed stopped answering Managed, Automox was named as an MDM. As soon as the change was approved, only Intune was.
    - E2E-LT-07 reads Unknown, "Was Managed", with when Intune last saw it.
    - The device window says "Unmanaged · not in Fake Intune".
    - "Workstations are managed" (CHB-37), run again, uses the same words: "Not in an MDM: not in Fake Intune", and "last saw it 13 Oct 2026, 60 days ago".

    Not seen: a device only in Automox (E2E-LT-16, not loaded yet).
    Screenshot: ~/compass-uat/sprint-140/COM-2540/
- id: 01M9Q963F1D3YCRSWC5ND5S351
  author: Steve Vine
  at: 2026-12-13T08:44:20.833112Z
  text: |-
    Production, 13 Dec: the Automox · Devices feed no longer answers Managed (approved and applied by Steve on screen; 1,114 devices read, none added or removed). Intune and Jamf Pro are now the only MDMs.

    "Workstations are managed" (CHB-37): 126 of 1,134 fail, up from 21; about 124 was expected. 84 are in Intune, which hasn't heard from them for 30 days or more; 42 are in neither MDM, 24 of those known only to Entra ID.

    Spot-checked: COFFEESTATION reads Unmanaged (12 Dec, before the apply), MAC-00032 Managed, MP-90414 Unknown (Intune last saw it in July).

    Found: which feeds count as an MDM or EDR is taken from the saved mapping, so Managed changed as soon as the change was saved, before it was approved.
assignee: steve
label:
- improvement
priority: medium
task_status: review
---
Decided by Steve, 12 Dec 2026: "Managed should mean it's managed by an MDM, therefore something that shows up in Entra or Automox without being in Intune or Jamf would be Unmanaged."

**Changed the same day:** old answers follow the standard rule (COM-2542, build that first).

## Today
Managed is green when every source that answers says yes. Entra ID's own flag counts, and so does simply being in Automox. So a laptop with the patching agent but no MDM reads Managed, one only SentinelOne sees reads "Doesn't say", and a Mac that Jamf manages reads Disagree because Entra ID says no. The check is looser still: any one yes passes.

## What people see after this
- **Green "Managed":** an MDM feed has the device now, says it manages it, and saw it recently.
- **Purple "Managed [9d]":** the same, but the MDM hasn't seen it since "Out of date at" (7 days to start).
- **Plain "Unknown":** an MDM feed still lists it as managed, but hasn't seen it since "Discarded at" (30 days to start).
- **Red "Unmanaged":** everything else, including devices only Entra ID, Automox or SentinelOne knows. It shows at once and doesn't wait for a limit. Its age shows only when an MDM feed itself says no.
- **Disagree** only when two MDM feeds give different answers and neither has been discarded.
- **The device window** says why: "Yes", badged with the MDM, or "No · not in Intune or Jamf Pro", naming the company's MDM feeds. Entra ID's own flag stays with the Entra ID facts, labelled "Managed, as Entra ID has it", and no longer sets the window's Managed pill.
- **"Workstations are managed" (CHB-37)** uses the same answer as the column. It passes only if an MDM feed says it manages the device and that answer hasn't been discarded. Purple passes. Unknown fails, saying when the MDM last saw it.

## How Compass knows which sources are MDMs
**The Devices feeds that answer "Managed".** No service is named in code (ADR 0147 §9). A company that changes MDM maps Managed in the new feed, and nothing else changes.
- Entra ID is never an MDM here: it repeats what the MDM told it.
- A device gone from its MDM's feed is Unmanaged, even if other sources still see it.
- A company with no feed that answers Managed keeps today's rule (Entra ID's flag), so its whole fleet doesn't turn red. That flag ages by COM-2542 too.
- The wording of the Managed answer, where a feed is set up, changes to say it's for MDM feeds only: a patching or EDR agent leaves it empty.

## The Automox feed must stop answering Managed
On production the Automox · Devices feed sets Managed to yes for every device. That comes out of its mapping, previewed and **approved by Steve on screen**. COM-2539 changes the same feed, so do both in one approval. Until it's done, Automox still counts as an MDM. Check the staging Fake Automox feed too.

## Effect on production (12 Dec)
CHB-37 goes from 21 of 1,129 failing, 4 couldn't be told, to about **124 failing, none untold**: about 41 with no MDM, and 83 whose MDM last saw them 30 or more days ago. Of the 41, these 20 are new:
- **In Automox, no MDM (13):** COFFEESTATION, MP-38147, MP-39239, MP-47641, MP-69489, MP-73065, MP-74802, MP-93009, MP-93086, MP-95865, MPB-08033, MPB-19223, MPWXBMS.
- **SentinelOne only (4):** DESKTOP-89EUFHF, MP-65857, MP-83442, MP-95865 (a second row with the same serial number).
- **Entra ID only, flagged managed (3):** MP-29936, and the spare Entra ID records of MAC-00001 and MAC-00006, which merging would clear.

MAC-00032 and MAC-00033 go from Disagree to Managed.

## Done when
- [ ] The list, its Managed filter and sort, the device window, CHB-37 and Polaris all give the same answer, from one piece of code.
- [ ] CHB-37's description and failure wording say MDM: "Not in an MDM: not in Intune · Devices"; "Intune · Devices last saw it 9 Jul 2026".
- [ ] Amendment to ADR 0195 (§4 what Managed means, §6 the check).
- [ ] Tests: MDM yes; MDM no; only Entra ID yes; only a patching feed; only EDR; gone from the MDM; MDM yes with Entra ID no; two MDMs that differ; a company with no MDM feed; out of date and discarded, with a patching feed that saw it today.
- [ ] Staging: an E2E device in Fake Intune is Managed; one only in Fake Automox or only in Entra ID is Unmanaged.
- [ ] Production, after release and the feed change: MAC-00032 is Managed, COFFEESTATION is Unmanaged, MP-90414 is Unknown until Intune hears from it, and CHB-37 fails about 124.

## Notes
- Stacked on COM-2542, so no longer independent. No migration of its own.
- To check while building: whether Intune's device list includes devices it only knows through Defender for Endpoint and doesn't enrol. If so, the Intune feed's mapping should say no for those (configuration, not code).