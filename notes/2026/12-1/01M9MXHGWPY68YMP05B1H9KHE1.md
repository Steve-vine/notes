---
id: 01M9MXHGWPY68YMP05B1H9KHE1
created: 2026-12-12T10:42:23.254021Z
updated: 2026-12-12T10:42:27.091634Z
type: task
title: 'Inventory ▸ Devices: a "Patch status" column after EDR — Up to date (green), or how many days a patch has been missing (amber to 30, red after) — and "Doesn''t say" becomes "Unknown"'
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2538
sprint: sajrxtp
assignee: steve
label:
- improvement
priority: medium
task_status: todo
---
Raised by Steve, 12 Dec 2026, on production v0.44.0. The list shows how many patches a device is missing, but not for how long: two that came out yesterday are fine, two from six months ago aren't.

## What people see after this
A new **Patch status** column, straight after EDR, drawn the same way as Managed, Compliant, Encrypted and EDR:

| What's known | Shown |
|---|---|
| No source gives patch information | plain "Unknown", no pill |
| No critical or high patch missing | green pill, "Up to date" |
| Oldest one missing for 30 days or fewer | amber pill, "12 days" |
| Oldest one missing for more than 30 days | red pill, "94 days" |

**"Unknown" replaces "Doesn't say"** in the other columns of this list too: Managed, Compliant, Encrypted, EDR and Missing patches.

The Missing patches count stays, after Patch status.

## What the days count from
**Assumption, for Steve to confirm: critical and high patches only.**
- It's the date Compass already holds from the Automox feed, and what "Workstations are patched" (CHB-41) judges, so the two never contradict each other about which patches matter.
- Counting every patch would leave almost nothing green. In the first 200 production devices by name (12 Dec), 131 have patch information: 3 miss nothing at all, 38 miss only lower-severity patches, 90 miss a critical or high one. 200 of 1,570, so a guide only.
- If Steve chooses every patch instead: the feed needs a second date. Don't re-point "Oldest missing patch", or CHB-41 would start failing devices for old low-severity patches.

## Rules
- Days are whole days from the oldest missing patch's date to today. 30 is amber, 31 is red. "1 day", not "1 days".
- A source that counts missing patches but not critical and high: 0 missing is "Up to date"; more than 0 is "Unknown". The same where critical or high patches are missing but no date was given.
- Hovering says more: "2 critical or high missing since 10 Nov 2026 · 5 missing in all", with the source and when it last saw the device. For a green one with lower-severity patches: "No critical or high missing · 5 others".
- If two sources differ, the worse counts, as for the other answers.
- Sortable by days: up to date first, then fewest to most; Unknown sorts as blanks do in the other columns.
- A Patch status filter, like EDR's: Up to date, 30 days or fewer, More than 30 days, Unknown.
- The colours are a glance; the check is unchanged. It fails a device at 14 days, so an amber device can fail "Workstations are patched".
- Nothing here knows about Automox (ADR 0147 §9): any feed that fills these answers drives the column.

## Done when
- [ ] Patch status shows after EDR with the four states above, sorts and filters, and can be shown, hidden and resized like the other columns.
- [ ] No "Doesn't say" left in the list. The device window's "No source says" (COM-2535) is unchanged.
- [ ] Polaris gives each device's patch status when it lists devices, and says "unknown" where it said "doesn't say".
- [ ] Tests: 0, 1, 30 and 31 days; only lower-severity missing; no patch information; missing but no date; sort and filter.
- [ ] Staging: E2E-LT-10 (none missing) is green; a device only Entra ID knows reads Unknown.
- [ ] Production, after release: MAC-00010 is Up to date (5 lower-severity missing), MAC-00001 is red (2 critical or high since 10 Nov).

## Notes
- Expected to be independent: the devices list already receives the counts and the oldest date, so no migration and no API change. No change to the Automox feed either.
- Code: `CoverageCell` and `NOT_SAID` in `app/frontend/src/inventory/devices/FleetParts.tsx`; columns, sorts and filters in `DevicesTab.tsx`; `_fleet_row` / `_said` in `assistant/tools/inventory_technology.py`.