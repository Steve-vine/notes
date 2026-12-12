---
id: 01M9MXHGWPY68YMP05B1H9KHE1
created: 2026-12-12T10:42:23.254021Z
updated: 2026-12-12T10:50:11.3737Z
type: task
title: 'Inventory ▸ Devices: a "Patch status" column after EDR — Up to date (green), or how many days a patch has been missing (amber up to the limit in Settings, red after) — and "Doesn''t say" becomes "Unknown"'
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2538
sprint: sajrxtp
blocked_by:
- 01M9MXZBZHXTNT294QW6G994X2
assignee: steve
label:
- improvement
priority: medium
task_status: todo
---
Raised by Steve, 12 Dec 2026, on production v0.44.0. The list shows how many patches a device is missing, but not for how long: two that came out yesterday are fine, two from six months ago aren't.

**Changed the same day:** which severities count, and the number of days, are now settings (COM-2539, build that first). They replace the fixed "critical and high" and "30 days" this task first had.

## What people see after this
A new **Patch status** column, straight after EDR, drawn the same way as Managed, Compliant, Encrypted and EDR. "Counted" means the severities ticked in Inventory ▸ Settings ▸ Device patching; "the limit" is its number of days (14 to start).

| What's known | Shown |
|---|---|
| No source gives patch information | plain "Unknown", no pill |
| No counted patch missing | green pill, "Up to date" |
| Oldest counted one missing for no longer than the limit | amber pill, "12 days" |
| Oldest counted one missing for longer than the limit | red pill, "94 days" |

**"Unknown" replaces "Doesn't say"** in the other columns of this list too: Managed, Compliant, Encrypted, EDR and Missing patches.

The Missing patches count stays, after Patch status, and still counts every severity.

## Rules
- Days are whole days from the oldest counted patch's date to today. At the limit is amber, one day over is red. "1 day", not "1 days".
- Red here and failing "Workstations are patched" (CHB-41) are the same judgement, from one piece of code, for the devices that check covers.
- A source that counts missing patches but gives no severity: 0 missing is "Up to date"; more than 0 is "Unknown". The same where counted patches are missing but no date was given.
- Hovering says more: "2 critical or high missing since 10 Nov 2026 · 5 missing in all", with the source and when it last saw the device. For a green one with others missing: "No critical or high missing · 5 others".
- If two sources differ, the worse counts, as for the other answers.
- Sortable by days: up to date first, then fewest to most; Unknown sorts as blanks do in the other columns.
- A Patch status filter, like EDR's: Up to date, Within the limit, Over the limit, Unknown.
- Nothing here knows about Automox (ADR 0147 §9): any feed that fills these answers drives the column.

## Done when
- [ ] Patch status shows after EDR with the four states above, sorts and filters, and can be shown, hidden and resized like the other columns.
- [ ] Changing the ticked severities or the days in Settings changes the column on the next load.
- [ ] No "Doesn't say" left in the list. The device window's "No source says" (COM-2535) is unchanged.
- [ ] Polaris gives each device's patch status when it lists devices, and says "unknown" where it said "doesn't say".
- [ ] Tests: 0 and 1 day, at the limit and one over; only uncounted severities missing; no patch information; missing but no date; sort and filter.
- [ ] Staging: E2E-LT-10 (none missing) is green; a device only Entra ID knows reads Unknown.
- [ ] Production, after release, with Critical and High ticked: MAC-00010 is Up to date (5 others missing), MAC-00001 is red (2 critical or high since 10 Nov).

## Notes
- On the chain, stacked on COM-2539, which adds the settings and the patch list. In the first 200 production devices by name (12 Dec, of 1,570), 131 have patch information: with Critical and High counted 41 are up to date; with every patch counted only 3 would be.
- Code: `CoverageCell` and `NOT_SAID` in `app/frontend/src/inventory/devices/FleetParts.tsx`; columns, sorts and filters in `DevicesTab.tsx`; `_fleet_row` / `_said` in `assistant/tools/inventory_technology.py`.