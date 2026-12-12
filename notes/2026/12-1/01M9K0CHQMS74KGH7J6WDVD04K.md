---
id: 01M9K0CHQMS74KGH7J6WDVD04K
created: 2026-12-11T16:53:37.140866Z
updated: 2026-12-12T09:07:55.252646Z
type: task
title: A device's answers in one "Device details" box, each answer badged with the sources that gave it, instead of one box per source full of "Doesn't say"
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2535
sprint: sajrxtp
comments:
- id: 01M9K259WN4WQ7B2G9T78R5RNB
  author: Steve Vine
  at: 2026-12-11T17:24:36.884931Z
  text: |-
    Merged in PR #2526 (0f1396af6), front end only. Decisions made while building it:
    - The device window (opened from the device's name) now reads the same device data as Inventory ▸ Devices, so it can show Entra ID's answer beside the feeds'. Both windows show identical Device details. The Managed/Compliant pills at the top still come from Entra ID alone.
    - Some devices aren't in the Devices list, e.g. with Devices from the directory off. For these the box is built from the feeds' answers, and the screen picks the answer that counts using the server's rule: live sources only, a "no" wins, the higher number wins.
    - A gone source's answer that differs from the live one gets its own greyed line, not "Sources disagree", because it no longer counts.
    - Oldest missing patch is treated as descriptive, so it's hidden when no source gives it. Missing patches reads "12 (3 critical or high)".
    - Lost: each source's "Read <time>" line. A device only Entra ID knows now shows Entra ID's answers instead of "No Devices feed names this device".
    - Tests: DeviceSources.test.tsx (new) and DevicesTab.test.tsx. Vitest passes across Inventory, Access and the screen conventions (365 tests), plus tsc, eslint and prettier.
    Staging check to follow with COM-2534.
- id: 01M9K63HFY8B2V4WYN7CRSFFHT
  author: Steve Vine
  at: 2026-12-11T18:33:33.437817Z
  text: |-
    Staging check: **Passed** on 2e778eb90, as E2E Admin A in E2E Test Company.
    - **E2E-LT-10** (Fake Automox, Fake Intune, Fake SentinelOne), opened from its name. It shows one Device details box, with no per-source boxes and no "Where the sources disagree" list.
      - Managed: Yes, badged Fake Automox and Fake Intune.
      - Encrypted: "No · Sources disagree", then Fake Intune Yes · Fake SentinelOne No.
      - Agent version: Fake Automox 2.4.1 · Fake SentinelOne 24.2.3.471.
      - Primary user: three spellings, each with its badge.
      - Serial number: one value with three badges.
      - No "Doesn't say" lines.
    - **E2E-LT-09** (Automox + Intune): Protected and Active threats read "No source says". Fields no source gives are absent. It's still two rows on staging, with a "Same device as…?" suggestion.
    - **MAC-00001** (Entra ID only): its answers are badged Entra ID.
    Screenshots: ~/compass-uat/sajrxtp/COM-2535/. Production (MAC-00032) waits for the release.
- id: 01M9K6CCMHD7P2Q5353PVP9NCS
  author: Steve Vine
  at: 2026-12-11T18:38:23.377367Z
  text: |-
    Pre-UAT (testing session), 11 Dec 18:35, staging 2e778eb90, E2E Admin A in E2E Test Company: **Passed**.

    - **E2E-LT-10**, opened from its name: one Device details box. No per-source boxes, no "Where the sources disagree", no "Doesn't say".
      - Last seen 11 Dec 17:09, badged Fake Automox.
      - Managed Yes (Automox, Intune), Compliant Yes (Intune).
      - **Encrypted: "No · Sources disagree"**, then Fake Intune Yes · Fake SentinelOne No.
      - Protected Yes and Active threats 0 (SentinelOne). Missing patches "0 (0 critical or high)" (Automox).
      - Agent version per source: Automox 2.4.1 · SentinelOne 24.2.3.471.
      - Primary user: three spellings, each badged. Serial E2EX0010 once, with three badges.
      - Operating system: three values, each badged.
      - Make and model, Ownership and IP addresses: one badge each.
    - **E2E-LT-09** (the Automox + Intune row): **Protected and Active threats read "No source says"**. Agent version shows Automox only. Fields no source gives are absent.
    - **DESKTOP-DFCRA8P** (Entra ID only): Encrypted, Protected, Active threats, Missing patches and Needs a restart each read "No source says". Last seen, Managed, Compliant and Operating system are badged Entra ID.

    Screenshot: ~/compass-uat/sajrxtp/COM-2535/com2535-lt10-device-details.png. Production (MAC-00032, four sources) waits for the release.
- id: 01M9MR4HQM6154GH6ZQ3EAJKCW
  author: Steve Vine
  at: 2026-12-12T09:07:55.252417Z
  text: |-
    Production, 12 Dec, on v0.44.0: the data behind MAC-00032's box is right. **The box itself still needs a look on screen**: this session reads production through Polaris and has no production browser sign-in.
    - Four sources: Entra ID, Automox (joined by name), Jamf Pro and SentinelOne (both by serial number).
    - Managed: counts as No, sources disagree. Entra ID No; Automox Yes; Jamf Pro Yes.
    - Encrypted Yes, Protected Yes, Active threats 0, Missing patches 3 (2 critical or high), Needs a restart Yes, Compliant No.

    To check: Inventory ▸ Devices ▸ MAC-00032 shows one Device details box, with Managed reading "No · Sources disagree" and each source's answer under it.
assignee: steve
label:
- improvement
priority: medium
task_status: review
---
Raised by Steve, 11 Dec 2026, on production after the Jamf Pro and Intune software feeds went live.

## What's wrong
Both device screens repeat every field once per source:
- the device window (opened from the device's name in Inventory ▸ Devices) has a "Sources" section;
- the sources window (opened from the source pills) shows the same per-source boxes under its Sources table and "Where the sources disagree".

Each box lists all 17 answers, whether or not that source gives them. A Mac seen by Entra ID, Automox, Jamf Pro and SentinelOne shows about 70 lines, mostly "Doesn't say", and you have to compare boxes by eye to see who said what.

## What people see after this
One **Device details** box, each field once, with a small badge for each source that gave the answer (e.g. "Intune", "Jamf Pro"). Hovering a badge shows the source's full name and when it last saw the device.
- **The same answer from several sources:** one value, several badges. For example, "Encrypted: Yes", badged Intune and Jamf Pro.
- **Coverage answers that differ** (managed, compliant, encrypted, protected, active threats, missing patches, needs a restart):
  - the field shows the answer that counts (the worse, as today) and is marked "Sources disagree";
  - under it, each source's answer with its badge. For example, "Managed: No, sources disagree", then "Entra ID: No · Jamf Pro: Yes · Automox: Yes".
  - This replaces the separate "Where the sources disagree" list.
- **Descriptive fields that differ** (primary user, operating system and version, make and model, serial number, IP addresses, ownership): each distinct value with its badges, the most recently seen source first, and no "disagree" warning, since different spellings of a user are normal.
  - Values that differ only in capitals are one value.
  - **Agent version** is always per source, since each tool has its own agent ("Jamf Pro 11.34.1 · SentinelOne 25.4.2").
  - A feed's own named facts show with that feed's badge.
- **What no source gives:**
  - The coverage answers are always listed, reading "No source says" once, because their absence matters to the checks.
  - Every other field is left out when no source gives it. No "Doesn't say" lines.
- **Per-source detail stays in the Sources table** of the sources window: source, name there, how it joined, last seen, gone, and Split off. Last seen in Device details is the latest of any source, badged.
- Both screens use the same Device details box. The device window shows it where "Sources" is today, after the Entra ID facts.

## Rules
- Display only: no change to what's stored, joined or counted, or to which answer counts. The worse still counts, exactly as the checks judge it.
- Screen conventions (brief/information-architecture.md): badges never truncate, and fields on one row line up.
- An answer from a source that's gone (greyed in the Sources table) still shows, with its badge greyed. It counts for as long as it counts today.

## Done when
- [x] One Device details box on both device screens. No per-source answer boxes. "Where the sources disagree" is folded into the fields.
- [x] Each answer carries the badges of the sources that gave it. The same answer from several sources shows once.
- [x] A coverage disagreement shows the answer that counts, "Sources disagree", and each source's answer with its badge.
- [x] Coverage answers no source gives read "No source says". Other fields no source gives are left out.
- [x] Tests (DevicesTab / FleetParts / DeviceSources): one source; several agreeing; a coverage disagreement (worse shown, each source listed); a descriptive field with two values; a field no source gives (coverage shown, descriptive hidden); agent version per source; a gone source's badge greyed.
- [ ] Staging: E2E-LT-09 (Fake Intune, Automox, SentinelOne) shows one box with badges.
- [ ] Production, after release: a Mac with four sources (e.g. MAC-00032) reads as one box, with Managed showing Entra ID's "No" against Jamf's and Automox's "Yes".

## Notes
- Independent: frontend only, using the per-source answers the screens already read. If it needs the API to group the answers, it joins the chain.