---
id: 01M9N0E11NVWNKMVSGRHJEE6AS
created: 2026-12-12T11:32:54.453893Z
updated: 2026-12-12T11:33:01.39522Z
type: task
title: 'Inventory ▸ Devices: the EDR column says what''s wrong — Protected, "Active threats", "Missing x days", "Agent faulty" or "No EDR" — matching the "Workstations run EDR" check, with a setting for how many days unseen counts as missing'
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2541
sprint: sajrxtp
blocked_by:
- 01M9MXZBZHXTNT294QW6G994X2
assignee: steve
label:
- improvement
priority: medium
task_status: todo
---
Asked for by Steve, 12 Dec 2026, after the production SentinelOne feed was corrected (below).

## Today
The EDR column is green whenever the EDR says its agent works. The check "Workstations run EDR" (CHB-40) also fails a device with active threats, or one the EDR hasn't heard from in 7 days. So on production 36 devices not heard from in 7 days or more, and two with active threats, show green and fail the check. Devices the EDR has never reported read "Doesn't say" and fail too.

## What people see after this
The EDR column, drawn as now:

| What's known | Shown |
|---|---|
| Agent working, seen recently, no active threats | green "Protected" |
| The EDR reports unresolved threats | red "Active threats" |
| The agent is installed but disabled, faulty or removed | red "Agent faulty" |
| The EDR hasn't seen it for the number of days set, or more | red "Missing 12 days" |
| No EDR feed has ever reported it, or has it now | red "No EDR" |
| The company has no EDR feed, or its EDR feeds don't cover the device's operating system (a phone) | plain "Unknown" |

Steve named "Active threats", "Missing x days" and "Agent faulty". "No EDR" is Claude's, kept as short.

**A setting on Inventory ▸ Settings**, in a **Device EDR** card beside Device patching (COM-2539):
- **Marked missing after … days without being seen:** a whole number, 1 to 90, starting at 7.
- Same people, same Save and activity log as Device patching, and the same for every company.

## Rules
- If more than one applies, the first of these shows: Active threats, Agent faulty, Missing, Protected.
- "Missing 7 days" starts once 7 full days have passed, exactly as the check judges it now, so nothing changes on the day this ships. Days are whole days, "1 day" not "1 days".
- **The column and CHB-40 are one judgement, from one piece of code.** The check's own "The EDR saw it within" limit goes. The check says it's set in Inventory ▸ Settings and links there, and a changed limit is carried over as in COM-2539.
- Two EDR sources on one device: a threat in either shows. Otherwise it's Protected if either has a working agent seen recently, as the check does now.
- Hovering says more: "2 active threats · SentinelOne last saw it 11 Dec 2026 16:47".
- The EDR filter gains the same answers: Protected, Active threats, Agent faulty, Missing, No EDR, Unknown. Sorting groups them, longest missing first within Missing.
- The device window's Protected line gives the same answer and reason.
- Nothing here knows about SentinelOne (ADR 0147 §9): an EDR feed is any Devices feed that answers Protected.
- The help text for the Protected answer, where a feed is set up, says it means "installed and working", **not online at the moment of the read**.

## Done when
- [ ] The column, filter, sort, device window, CHB-40 and Polaris all give the same answer.
- [ ] The setting saves, refuses anything outside 1–90, and changes the column on the next load and the check at its next run.
- [ ] CHB-40's failures use the same words: "Active threats: 2", "Missing 12 days: SentinelOne · Devices", "Agent faulty", "No EDR".
- [ ] With the setting at 7, CHB-40 gives the same result as before.
- [ ] Amendment to ADR 0195 (§4 what Protected means, §6 and call 4 the check period now set in Inventory ▸ Settings).
- [ ] Tests: each state; the order when several apply; just under and at 7 days; two EDR sources; a phone; a company with no EDR feed; gone from the EDR; the limit carried over.
- [ ] Staging: the Fake SentinelOne feed stops using "active" for Protected and uses the agent's state, as production now does, with test devices for each state.
- [ ] Production, after release: MP-45779 reads Active threats if still unresolved, MP-13610 reads Agent faulty, and the number of red devices in scope matches CHB-40.

## Notes
- On the chain: a migration (the setting) and an API change (the status). Stacked on COM-2539, which adds the settings beside it.
- **What was corrected on production, 12 Dec 11:19** (configuration only, approved by Steve): the feed filled Protected from SentinelOne's `isActive`, which is true only while the laptop is online. It now uses the agent's operational state ("na" is normal; anything else, or decommissioned or uninstalled, is No), and shows "Agent state" and "Online when read" as facts. CHB-40 went from 589 to 163 of 1,133 failing: 124 not in SentinelOne, 36 not heard from in 7 days, 2 with active threats, 1 faulty.