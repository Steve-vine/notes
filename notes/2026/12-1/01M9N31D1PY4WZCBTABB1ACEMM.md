---
id: 01M9N31D1PY4WZCBTABB1ACEMM
created: 2026-12-12T12:18:26.486682Z
updated: 2026-12-12T15:25:18.770976Z
type: task
title: 'Inventory ▸ Devices: one rule for old information — Managed, Compliant, Encrypted, EDR and Patch status turn purple with their age when out of date, and read Unknown once discarded, with both limits set per column in Inventory ▸ Settings'
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2542
sprint: sajrxtp
blocked_by:
- 01M9MXZBZHXTNT294QW6G994X2
comments:
- id: 01M9N8CXCFJA4A4ND6SRQN372C
  author: Steve Vine
  at: 2026-12-12T13:52:06.542987Z
  text: |-
    Built and merged: PR #2530 (9c031ec01), all checks green. Not on staging yet: it deploys with the other four.

    What's there:
    - Inventory ▸ Settings has an Old information card: Managed, Compliant, Encrypted, EDR and Patch status, each with Out of date at and Discarded at, one Save, with the hint on EDR.
    - On Devices and in the device window, a good answer turns purple with its age, then reads Unknown. A bad one stays red with its age. Hovering says what it was and who last saw the device.
    - Each filter box offers all its answers plus Out of date and Unknown. Old saved links still work. Sorting keeps each answer together, newest first.
    - The checks use the same rule. A discarded answer fails CHB-37 and CHB-40, saying when the device was last seen, and can't be told for CHB-38 and CHB-39. CHB-43 is unchanged.
    - Polaris says the age, lists by the same answers, and reads and changes the limits.

    To know before a release:
    - CHB-40's own limit has gone. On production it was at the check's default (7 days), not a number anyone chose, so EDR's Discarded starts at 14 there.
    - If a source never says when it saw a device, the answer's age counts from when that source last listed it.
- id: 01M9NDQJHJ2J0HAYA3EQNNFV1K
  author: Steve Vine
  at: 2026-12-12T15:25:18.770791Z
  text: |-
    Claude's pre-UAT pass on staging ab07215f8 (E2E Test Company, as E2E Admin A): **Passed**.
    - Inventory ▸ Settings ▸ Old information shows the starting limits: Managed, Compliant and Patch status 7/30, Encrypted 7/90, EDR 7/14.
    - E2E-LT-07, quiet for 60 days: Managed, Compliant and Patch status read Unknown, Encrypted is purple with [60d], and its red EDR answer stays with [60d]. Hovering gives what it was and who last saw it.
    - With Encrypted discarded at 50 days it read Unknown; back at 90 it was purple again.
    - A Discarded limit below Out of date can't be saved, and the row says why.
    - Red answers on Entra ID devices show their age, such as "Not compliant [168d]".
    - All five filter boxes offer Out of date and Unknown, with counts, and find the right devices.

    Not seen: the 9-day stage, purple in Managed, Compliant, EDR and Patch status. That needs E2E-LT-13 and -14 loaded. The automated tests cover it.
    Screenshots: ~/compass-uat/sprint-140/COM-2542/
assignee: steve
label:
- improvement
priority: medium
task_status: review
---
Designed by Steve, 12 Dec 2026, with six additions agreed the same day, and the filters added after. Replaces the "Missing x days" pill first planned for EDR (COM-2541).

## Today
Managed, Compliant and Encrypted never look at how old an answer is, in the column or in the check. On production, 83 workstations in scope last checked in with their MDM 30 or more days ago: all 83 read Managed, 82 Encrypted and 35 Compliant. MP-90414 was in use on 12 Dec, but Intune had last heard from it 156 days before.

The filter boxes for Managed, Compliant, Encrypted and EDR offer only two answers each. A device reading "Doesn't say" can't be found with them.

## What people see after this
Each of the five columns has two limits, **Out of date at … days** and **Discarded at … days**.

| Age of the answer | A good answer (green or amber) | A bad answer (red) |
|---|---|---|
| Under "Out of date at" | as now: green "Managed" | as now: red "Unmanaged" |
| From "Out of date at" | **purple, with its age: "Managed [7d]"** | stays red, with its age: "Not encrypted [7d]" |
| From "Discarded at" | **plain "Unknown"** | stays red, with its age |

**A new card on Inventory ▸ Settings**, a table of the five with both limits:

| | Out of date at | Discarded at |
|---|---|---|
| Managed | 7 | 30 |
| Compliant | 7 | 30 |
| Encrypted | 7 | 90 |
| EDR | 7 | 14 |
| Patch status | 7 | 30 |

- Whole numbers, 1 to 365. Discarded can't be lower than Out of date. If they're equal, there's no purple stage.
- Same for every company, one Save, same people and activity log as the rest of the tab.
- A hint on EDR: "If your EDR removes quiet devices by itself, keep this below its limit." SentinelOne appears to do so at about 21 days: none of its 1,009 production devices has been quiet longer.

## Filters
**Each of the five columns has its own filter box**, offering that column's fixed answers, then **Out of date** and **Unknown**:

| Filter box | Its own answers | Every box |
|---|---|---|
| Managed | Managed, Unmanaged, Disagree | Out of date, Unknown |
| Compliant | Compliant, Not compliant, Disagree | Out of date, Unknown |
| Encrypted | Encrypted, Not encrypted, Disagree | Out of date, Unknown |
| EDR | Protected, Active threats, Agent faulty, No EDR | Out of date, Unknown |
| Patch status | Up to date, Within the limit, Over the limit | Out of date, Unknown |

- A filter matches what the pill says. A fixed answer finds it at any age, so "Managed" finds green and purple.
- **Out of date** finds every pill showing an age: purple, and red with an age.
- **Unknown** finds devices no source answers for, and those whose answer has been discarded.
- Every answer is always offered, even when no device has it.
- One choice per box, as now. Boxes combine with each other and the other filters, and the choice stays in the page's address. Links saved with today's filters keep working.
- The EDR box offers Protected and Not protected until COM-2541 brings its answers. The Patch status box arrives with its column (COM-2538).

## Rules
1. **Age belongs to the answer.** It's the whole days since the source giving the answer last saw the device, not since the device was last seen by anything or the feed last ran. A source that never says when counts from when its feed last listed the device. A limit is reached once that many full days have passed.
2. **Two sources.** Where they agree, the newest counts. An answer past its discard limit is dropped when another source has one that isn't, so it can't cause a Disagree.
3. **A bad answer is never discarded** when it's the only one left. **Active threats are never dropped at all**, even when another source is newer and clean.
4. **"[7d]", not "[7]"**: "Active threats [2]" would read as two threats. Screen readers hear "7 days old".
5. **Unknown isn't "not there".** A device no MDM feed has is red "Unmanaged" (COM-2540). One no EDR feed has is red "No EDR" (COM-2541). Neither goes purple, and neither waits for a limit.
6. **The checks use the same judgement, from one piece of code.**
   - Out of date: the last answer still counts, pass or fail.
   - Discarded: "Workstations are managed" (CHB-37) and "Workstations run EDR" (CHB-40) **fail**, saying when it was last seen. Policy (CHB-38), encryption (CHB-39) and patching (CHB-41) count it as **couldn't be told**.
   - Without this a lost laptop would stop failing by staying quiet.
   - "Workstations report in" (CHB-43) keeps its own limit and is unchanged.
   - CHB-40's own "The EDR saw it within" limit goes, and it links to Settings. A company that had changed it: carry it over as EDR's Discarded limit if it's the only company with a Devices feed, otherwise use 14 and say so in the PR.

**Hovering** gives the answer, its source and the date, for purple and for Unknown: "Was Managed: Intune last saw it 31 Oct 2026, 42 days ago".

**Sorting** keeps each value together, newest first.

**The device window** shows the same pills. Each source's own facts stay as that source gave them, with their dates.

**Missing patches** (the count) reads Unknown when Patch status has been discarded.

## Expected effect on production (12 Dec figures)
- **CHB-40:** 163 of 1,133 failing becomes about 140, as 23 laptops quiet for 7 to 13 days go purple instead of failing.
- **CHB-37:** with COM-2540, about 124 failing (41 with no MDM, 83 quiet for 30 days or more), up from 21.
- **CHB-38 and CHB-39:** up to 35 and 18 move from passing to couldn't be told.

## Done when
- [ ] The card saves all ten limits and refuses bad ones. Changing one changes the list on the next load and the checks at their next run.
- [ ] Managed, Compliant, Encrypted and EDR follow the rule in the list, filters, sort, device window, checks and Polaris. Patch status does so as part of COM-2538.
- [ ] Each of those columns has a filter box with its fixed answers, Out of date and Unknown. For any one box, the fixed answers and Unknown together account for every device in the list, each once.
- [ ] Purple is readable in light and dark, and distinct from red and orange.
- [ ] Polaris says the age ("managed, as of 12 days ago"), can list devices by the same filter answers, and can read and change the limits with the same rights as on screen.
- [ ] Amendment to ADR 0195 (§4 how old answers are treated, §6 and call 4 the checks).
- [ ] Tests: the day before and the day of each limit; equal limits; red past discard; two sources agreeing, differing, and one past discard; an old threat beside a newer clean source; no last-seen date; each check at each stage; every answer in every filter box, and an old saved link.
- [ ] Staging: E2E devices at each stage in the fake feeds, with dates relative to today.
- [ ] Production, after release: MP-11136 (46 days) reads Unknown for Managed and "Encrypted [46d]" in purple, until Intune hears from it. MP-90414 stays red for Compliant.

## Notes
- On the chain: a migration (the limits) and an API change (each answer's age). Stacked on COM-2539, which adds settings to the same tab. COM-2538, COM-2540 and COM-2541 build on this one.
- Nothing here knows about a service (ADR 0147 §9).
- Entra ID's last-seen date runs behind: in a sample of 139 active production workstations, 54 of its 133 dates were 7 days old or more, against 9 of 111 for Intune. Rule 2 covers it wherever an MDM also answers.
- Code: the boxes are `dmanaged`, `dcompliant`, `dencrypted` and `dedr` in `app/frontend/src/inventory/devices/DevicesTab.tsx`, each yes or no today.