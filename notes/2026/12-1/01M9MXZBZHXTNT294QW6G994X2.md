---
id: 01M9MXZBZHXTNT294QW6G994X2
created: 2026-12-12T10:49:56.977697Z
updated: 2026-12-13T08:44:27.679406Z
type: task
title: 'Inventory ▸ Settings: "Device patching" — which missing patches count (Critical, High, Medium, Low) and after how many days a device fails — followed by the Devices list and the "Workstations are patched" check'
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2539
sprint: sajrxtp
comments:
- id: 01M9N6QGG3JZT02EZY4R9G2E8M
  author: Steve Vine
  at: 2026-12-12T13:22:56.643481Z
  text: |-
    Built and merged: PR #2529 (f56e736d1), all checks green. Not on staging yet: it deploys with the other four.

    What's there:
    - Inventory ▸ Settings has a Device patching card: tick which severities count (Critical and High to start, at least one) and the days (14 to start, 1 to 365). Same for every company, Inventory admins, in the activity log with before and after.
    - "Workstations are patched" (CHB-41) has no limit of its own. It links to the setting, names what it counted and says what each result counted by.
    - Devices feeds have an optional "Missing patches, listed" answer. A patch with no severity is never counted. A feed without the list answers only while exactly Critical and High are ticked.
    - Polaris reads and changes both settings.

    Decided while building:
    - Days are whole days by date: 14 days passes, 15 fails. Before, it was 14 × 24 hours to the minute.
    - Production's CHB-41 is at the default of 14, so nothing changes there when this is released.
    - Inventory settings weren't in the activity log at all before. Review cadence changes are now recorded too.

    For production after a release: the Automox Devices feed needs the list added, and you approve it on screen.
- id: 01M9NDQEX2TFFYV2F9C25DQ6MS
  author: Steve Vine
  at: 2026-12-12T15:25:15.042614Z
  text: |-
    Claude's pre-UAT pass on staging ab07215f8 (E2E Test Company, as E2E Admin A): **Passed**.
    - Inventory ▸ Settings ▸ Device patching starts at Critical and High, 14 days.
    - With Medium also ticked and 2 days: E2E-LT-11 went from Up to date to "20 days" on the next load. Put back to Critical and High, 14 days: Up to date again.
    - The Fake Automox feed now lists missing patches with severity and date, and all 12 devices were read.

    Needed on production: changing the Automox feed sends it back for approval. On staging its first run was then held ("managed came back empty on almost every item"), which is expected. So it took Approve, then Apply.

    Not seen: low and unrated patches on a device. That needs the new test laptops loaded (E2E-LT-16).
    Screenshot: ~/compass-uat/sprint-140/COM-2539/
- id: 01M9Q96A4ZZ61X97FPBFMNCYJD
  author: Steve Vine
  at: 2026-12-13T08:44:27.678935Z
  text: |-
    Production, 13 Dec: the Automox · Devices feed now lists each missing patch with its name, severity and date (approved and applied by Steve on screen; 1,114 devices read, all mapped). Patches ignored in Automox are left out; ones with no severity never count. Any severity can now be ticked in Inventory ▸ Settings ▸ Device patching; it stays at Critical and High, 14 days.

    "Workstations are patched" (CHB-41): 87 of 1,053 fail, 81 couldn't be told; it was 90 on the previous Automox read.

    Spot-checked: MAC-00010 is up to date with 2 others missing, MAC-00006 is over the limit at 34 days, MAC-00013 is within it at 3 days.
assignee: steve
label:
- improvement
priority: medium
task_status: review
---
Asked for by Steve, 12 Dec 2026. Which patches matter, and how old one must be before a device counts as unpatched, become settings instead of being fixed at critical and high.

## What people see after this
A new **Device patching** card on Inventory ▸ Settings, under Review cadence:
- **Count missing patches:** tick boxes for Critical, High, Medium and Low. At least one must be ticked. Critical and High are ticked to start.
- **Failed when greater than … days:** a whole number, 1 to 365, starting at 14.
- Its own Save. Same people as the rest of the tab (Inventory administrators), and recorded in the activity log with before and after.

Both settings are used in two places, so they always agree:
- **Inventory ▸ Devices ▸ Patch status** (COM-2538): amber up to the number of days, red after it.
- **The "Workstations are patched" check** (CHB-41): a device fails when a counted patch has been missing for more than that many days.

## Decisions made writing this
- **It starts at 14 days, not 30.** The published Patch Management Policy gives critical and high updates 14 days from release, as does Cyber Essentials (SU4, met by VUM.1), and 14 is the check's limit today. Nothing changes on the day this ships.
- **The check's own "missing for at most" limit goes.** The check says the limit is set in Inventory ▸ Settings, and links there. Two separate numbers would let a device show amber while failing the check. A company that had changed its own limit: carry it over if it's the only company with a Devices feed, otherwise use 14 and say so in the PR.
- **The same for every company**, like Review cadence on the same tab.
- **Patches with no severity are never counted**, because none of the four boxes covers them. They still show in the Missing patches count and in the Patch status hover.
- **One number covers every ticked severity.** The policy allows 30 days for other updates, so ticking Medium and Low holds them to the same limit as Critical. A limit per severity would be a later task.

## What has to change underneath
Today a Devices feed gives a count for critical and high together and one date. The settings need the severity and date of each missing patch.
- The Devices area gains one optional list, **Missing patches, listed**: each entry's name, severity (critical, high, medium, low, or none) and the date it was released or first seen. General, for any feed (ADR 0147 §9).
- Compass keeps the list against the sighting and works out the count and oldest date from the ticked severities when it's read. Changing a setting therefore applies at once, without waiting for the next feed run.
- A feed that doesn't send the list keeps working. With exactly Critical and High ticked, its existing count and date are used. With any other ticks its answer is Unknown, unless it says no patches are missing at all.
- A list the source doesn't give leaves what was there unchanged; an empty list means none are missing.

## Done when
- [ ] The card saves, refuses no ticks and days outside 1–365, and is read-only or hidden for people who can't administer the inventory, as Review cadence is.
- [ ] Changing a setting changes Patch status on the next load, and the check at its next run.
- [ ] CHB-41's wording, notes and failures name what's counted ("2 critical or high patches missing since 10 Nov 2026"; "3 critical, high or medium …").
- [ ] With the starting settings and the feed unchanged, CHB-41 gives the same result as before.
- [ ] Polaris can read and change both settings, with the same rights as on screen, and the setup guidance for Devices feeds covers the new list.
- [ ] Amendment to ADR 0195 (§4 the new list, §6 and call 4 the check period now set in Inventory ▸ Settings).
- [ ] Tests: each tick combination that matters; 14 and 15 days; unrated patches ignored; a feed without the list; the limit carried over.
- [ ] Staging: the Fake Automox Devices feed sends the list. Its test data needs low and unrated patches with dates.
- [ ] Production, after release: the Automox · Devices feed is changed to send the list, previewed, and **approved by Steve on screen**. Until then only Critical and High can be judged there.

## Notes
- On the chain: a migration (the settings and the list) and an API change.
- To check while building: which severity names Automox sends besides critical, high, medium and low. Its documentation also mentions None, Unknown and no known CVEs; all of those are "none" here.
- Medium, low and unrated patch dates have never been read on production, so the effect of ticking Medium and Low isn't known until the feed changes.