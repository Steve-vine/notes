---
id: 01M9MXHGWPY68YMP05B1H9KHE1
created: 2026-12-12T10:42:23.254021Z
updated: 2026-12-12T15:25:53.976984Z
type: task
title: 'Inventory ▸ Devices: a "Patch status" column after EDR — Up to date (green), or how many days a patch has been missing (amber up to the limit in Settings, red after) — and "Doesn''t say" becomes "Unknown"'
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2538
sprint: sajrxtp
blocked_by:
- 01M9MXZBZHXTNT294QW6G994X2
- 01M9N31D1PY4WZCBTABB1ACEMM
comments:
- id: 01M9N9HVM4C8CRE9SDYSWQV5A9
  author: Steve Vine
  at: 2026-12-12T14:12:17.156251Z
  text: |-
    Built and merged: PR #2531 (287b22302), all checks green. Not on staging yet: it deploys with the other four.

    What's there:
    - A Patch status column after EDR: green "Up to date", amber "12 days" up to the limit, red "94 days" after it, plain "Unknown". Old answers follow Old information, and the days keep counting while a device is quiet.
    - Hovering gives what's missing, since when, how many in all, and who last saw the device.
    - It sorts by days, has its own filter box, and shows in the device window too.
    - "Unknown" replaces "Doesn't say" in the list and from Polaris, which also gives and filters by patch status.
    - "Workstations are patched" (CHB-41) uses the same code as the column.

    Changed behaviour: a source that only counts pending patches, with no severity or date, used to fail a device by also saying "not compliant". Now none pending is Up to date, and any pending is Unknown.
- id: 01M9NDQP170F6EKTGQPFRKMV13
  author: Steve Vine
  at: 2026-12-12T15:25:22.343481Z
  text: |-
    Claude's pre-UAT pass on staging ab07215f8 (E2E Test Company, as E2E Admin A): **Passed**.
    - Patch status sits after EDR: E2E-LT-10 is green, E2E-LT-12 amber "3 days", E2E-LT-06 red "30 days", and a device only Entra ID knows reads Unknown.
    - Hovering on E2E-LT-06: "1 critical or high missing since 12 Nov 2026 · 1 missing in all", and who last saw it. On E2E-LT-11: "No critical or high missing · 1 other".
    - Sorting goes up to date, fewest to most days, with Unknown last both ways. The filter's Up to date, Within the limit and Over the limit find the right devices.
    - Polaris gives the same answers, and no "Doesn't say" is left in the list.
    - "Workstations are patched" fails E2E-LT-06 only.

    Not seen: purple ("Up to date [9d]") and red with an age ("94 days [31d]"). Those need E2E-LT-13, -17 and -18 loaded. The automated tests cover them.
    Screenshot: ~/compass-uat/sprint-140/COM-2538/
assignee: steve
label:
- improvement
priority: medium
task_status: review
---
Raised by Steve, 12 Dec 2026, on production v0.44.0. The list shows how many patches a device is missing, but not for how long: two that came out yesterday are fine, two from six months ago aren't.

**Changed the same day:**
- Which severities count, and the number of days, are now settings (COM-2539). They replace the fixed "critical and high" and "30 days" this task first had.
- Old answers follow the standard rule (COM-2542): purple with their age, then Unknown.

Build both of those first.

## What people see after this
A new **Patch status** column, straight after EDR, drawn the same way as Managed, Compliant, Encrypted and EDR. "Counted" means the severities ticked in Inventory ▸ Settings ▸ Device patching; "the limit" is its number of days (14 to start).

| What's known | Shown |
|---|---|
| No source gives patch information | plain "Unknown", no pill |
| No counted patch missing | green pill, "Up to date" |
| Oldest counted one missing for no longer than the limit | amber pill, "12 days" |
| Oldest counted one missing for longer than the limit | red pill, "94 days" |

**When the answer is old (COM-2542):**
- Green and amber turn purple with their age from "Out of date at": "Up to date [9d]", "12 days [9d]". The first number is how long a patch has been missing, the second how old the answer is, and the hover spells out both.
- Green and amber read plain "Unknown" from "Discarded at", and so does the Missing patches count.
- Red stays red and shows its age: "94 days [9d]".
- The days a patch has been missing keep counting while a device is quiet, so an amber one can turn red.

**"Unknown" replaces "Doesn't say"** in the other columns of this list too: Managed, Compliant, Encrypted, EDR and Missing patches.

The Missing patches count stays, after Patch status, and still counts every severity.

## Rules
- Days are whole days from the oldest counted patch's date to today. At the limit is amber, one day over is red. "1 day", not "1 days".
- Red here and failing "Workstations are patched" (CHB-41) are the same judgement, from one piece of code, for the devices that check covers.
- A source that counts missing patches but gives no severity: 0 missing is "Up to date"; more than 0 is "Unknown". The same where counted patches are missing but no date was given.
- Hovering says more: "2 critical or high missing since 10 Nov 2026 · 5 missing in all", with the source and when it last saw the device. For a green one with others missing: "No critical or high missing · 5 others".
- If two sources differ, the worse counts, as for the other answers, once any discarded answer has been dropped (COM-2542, rule 2).
- Sortable by days: up to date first, then fewest to most; Unknown sorts as blanks do in the other columns.
- A Patch status filter, like EDR's: Up to date, Within the limit, Over the limit, Out of date, Unknown.
- Nothing here knows about Automox (ADR 0147 §9): any feed that fills these answers drives the column.

## Done when
- [ ] Patch status shows after EDR with the four states above, sorts and filters, and can be shown, hidden and resized like the other columns.
- [ ] It follows its own Out of date and Discarded limits from Settings.
- [ ] Changing the ticked severities or the days in Settings changes the column on the next load.
- [ ] No "Doesn't say" left in the list. The device window's "No source says" (COM-2535) is unchanged.
- [ ] Polaris gives each device's patch status when it lists devices, with its age when out of date, and says "unknown" where it said "doesn't say".
- [ ] Tests: 0 and 1 day, at the limit and one over; only uncounted severities missing; no patch information; missing but no date; each state when out of date and when discarded; amber turning red while quiet; sort and filter.
- [ ] Staging: E2E-LT-10 (none missing) is green; a device only Entra ID knows reads Unknown.
- [ ] Production, after release, with Critical and High ticked: MAC-00010 is Up to date (5 others missing). MAC-00001 is red (2 critical or high since 10 Nov) and shows its age, as Automox last saw it on 12 Nov.

## Notes
- On the chain, stacked on COM-2542. In the first 200 production devices by name (12 Dec, of 1,570), 131 have patch information: with Critical and High counted 41 are up to date; with every patch counted only 3 would be.
- Code: `CoverageCell` and `NOT_SAID` in `app/frontend/src/inventory/devices/FleetParts.tsx`; columns, sorts and filters in `DevicesTab.tsx`; `_fleet_row` / `_said` in `assistant/tools/inventory_technology.py`.