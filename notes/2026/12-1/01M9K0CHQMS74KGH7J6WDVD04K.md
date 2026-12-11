---
id: 01M9K0CHQMS74KGH7J6WDVD04K
created: 2026-12-11T16:53:37.140866Z
updated: 2026-12-11T16:54:46.520858Z
type: task
title: A device's answers in one "Device details" box, each answer badged with the sources that gave it, instead of one box per source full of "Doesn't say"
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2535
sprint: sajrxtp
assignee: steve
label:
- improvement
priority: medium
task_status: active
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
- [ ] One Device details box on both device screens. No per-source answer boxes. "Where the sources disagree" is folded into the fields.
- [ ] Each answer carries the badges of the sources that gave it. The same answer from several sources shows once.
- [ ] A coverage disagreement shows the answer that counts, "Sources disagree", and each source's answer with its badge.
- [ ] Coverage answers no source gives read "No source says". Other fields no source gives are left out.
- [ ] Tests (DevicesTab / FleetParts / DeviceSources): one source; several agreeing; a coverage disagreement (worse shown, each source listed); a descriptive field with two values; a field no source gives (coverage shown, descriptive hidden); agent version per source; a gone source's badge greyed.
- [ ] Staging: E2E-LT-09 (Fake Intune, Automox, SentinelOne) shows one box with badges.
- [ ] Production, after release: a Mac with four sources (e.g. MAC-00032) reads as one box, with Managed showing Entra ID's "No" against Jamf's and Automox's "Yes".

## Notes
- Independent: frontend only, using the per-source answers the screens already read. If it needs the API to group the answers, it joins the chain.