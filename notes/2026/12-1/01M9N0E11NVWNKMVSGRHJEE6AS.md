---
id: 01M9N0E11NVWNKMVSGRHJEE6AS
created: 2026-12-12T11:32:54.453893Z
updated: 2026-12-12T15:25:29.619818Z
type: task
title: 'Inventory ▸ Devices: the EDR column says what''s wrong — Protected, "Active threats", "Agent faulty" or "No EDR" — matching the "Workstations run EDR" check'
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2541
sprint: sajrxtp
blocked_by:
- 01M9N31D1PY4WZCBTABB1ACEMM
comments:
- id: 01M9NBT3GZ3Y6WAWZVPDW2T18X
  author: Steve Vine
  at: 2026-12-12T14:51:44.543074Z
  text: |-
    Built and merged: PR #2533 (ab07215f8), all checks green. The first run failed on an unrelated SSH test whose connection dropped (1 of 6,799); the rerun passed. Staging is next, with the other four.

    What's there:
    - The EDR column reads Protected, Active threats, Agent faulty, No EDR or Unknown. The first that applies shows: a threat from any source, however old; then a faulty agent, unless another EDR says its agent works; then Protected, which turns purple and then Unknown by the Old information limits.
    - No EDR is red at once. Unknown is for a company with no EDR feed, or a device its EDR feeds don't cover, such as a phone.
    - "Workstations run EDR" (CHB-40) is the same judgement, in the same words: "Active threats: 2", "Agent faulty", "No EDR", or when the EDR last saw it. A device the EDR feeds don't cover no longer fails.
    - Hovering gives the number of threats and when the EDR last saw the device. The filter, sort, device window and Polaris follow.
    - The Protected answer's help text says installed and working, not online at the moment of the read.

    Decided while building:
    - An EDR that has the device but doesn't say how its agent is reads Unknown, not No EDR.
    - A saved link that asked for "Not protected" now finds Agent faulty.

    Test data: six more fake laptops are in the repo (E2E-LT-13 to -18), covering the new states of all five tasks, and Fake SentinelOne gives the agent's state. They aren't loaded on staging yet.
- id: 01M9NDQX4K25C91Q7M7GY4D5X1
  author: Steve Vine
  at: 2026-12-12T15:25:29.619364Z
  text: |-
    Claude's pre-UAT pass on staging ab07215f8 (E2E Test Company, as E2E Admin A): **Passed** on screen, with two things I **couldn't check** yet.
    - E2E-LT-12 reads Active threats (hover: "1 active threat · Fake SentinelOne last saw it 12 Dec 2026, 11:39"), E2E-LT-04 No EDR, E2E-LT-07 Agent faulty [60d], and the healthy ones Protected.
    - The filter finds each one, an old "no" link finds Agent faulty, and sorting groups them.
    - The device window and Polaris give the same answers.

    Couldn't check:
    1. "Workstations run EDR" (CHB-40) in its new words. I ran it, and it failed the right devices, but their reasons still read "1 active threat" and "EDR not active". Compass only files a check's result again when the number failing changes, or on the first run of a new day. That applies to every check and isn't new. The reasons should change with tomorrow's first run.
    2. Fake SentinelOne giving the agent's state, with Protected turning purple and then Unknown. The new test data (E2E-LT-13 to -15) isn't loaded on staging, and the feed still uses "active" until it is. That's why E2E-LT-07 reads Agent faulty.
    Screenshots: ~/compass-uat/sprint-140/COM-2541/
assignee: steve
label:
- improvement
priority: medium
task_status: review
---
Asked for by Steve, 12 Dec 2026, after the production SentinelOne feed was corrected (below).

**Changed the same day:** the "Missing x days" pill and its own setting are gone. How old answers are treated, and both of EDR's limits, now come from the standard rule (COM-2542, build that first).

## Today
The EDR column is green whenever the EDR says its agent works. The check "Workstations run EDR" (CHB-40) also fails a device with active threats, or one the EDR hasn't heard from in 7 days. So on production 36 devices not heard from in 7 days or more, and two with active threats, show green and fail the check. Devices the EDR has never reported read "Doesn't say" and fail too.

## What people see after this
The EDR column, drawn as now:

| What's known | Shown |
|---|---|
| Agent working, seen recently, no active threats | green "Protected" |
| The same, but not seen since "Out of date at" (7 days to start) | purple "Protected [9d]" |
| The same, but not seen since "Discarded at" (14 days to start) | plain "Unknown" |
| The EDR reports unresolved threats | red "Active threats", with its age once out of date |
| The agent is installed but disabled, faulty or removed | red "Agent faulty", with its age once out of date |
| No EDR feed has ever reported it, or has it now | red "No EDR" |
| The company has no EDR feed, or its EDR feeds don't cover the device's operating system (a phone) | plain "Unknown" |

Steve named "Active threats" and "Agent faulty". "No EDR" is Claude's, kept as short.

## Rules
- If more than one applies, the first of these shows: Active threats, Agent faulty, Protected.
- **The column and CHB-40 are one judgement, from one piece of code.** Green and purple pass. Red fails, and so does a discarded answer. A device the EDR feeds don't cover isn't failed for it.
- Two EDR sources on one device: a threat in either shows, however old. Otherwise it's Protected if either has a working agent whose answer hasn't been discarded, and the age is the newest one's.
- Hovering says more: "2 active threats · SentinelOne last saw it 11 Dec 2026 16:47".
- The EDR filter gains the same answers: Protected, Active threats, Agent faulty, No EDR, Out of date, Unknown. Sorting groups them.
- The device window's Protected line gives the same answer and reason.
- Nothing here knows about SentinelOne (ADR 0147 §9): an EDR feed is any Devices feed that answers Protected.
- The help text for the Protected answer, where a feed is set up, says it means "installed and working", **not online at the moment of the read**.

## Done when
- [ ] The column, filter, sort, device window, CHB-40 and Polaris all give the same answer.
- [ ] CHB-40's failures use the same words: "Active threats: 2", "Agent faulty", "No EDR", and for a discarded answer "SentinelOne · Devices last saw it 23 Nov 2026, 19 days ago".
- [ ] Amendment to ADR 0195 (§4 what Protected means).
- [ ] Tests: each state; the order when several apply; out of date and discarded; an old threat beside a newer clean agent; two EDR sources; a phone; a company with no EDR feed; gone from the EDR.
- [ ] Staging: the Fake SentinelOne feed stops using "active" for Protected and uses the agent's state, as production now does, with test devices for each state.
- [ ] Production, after release: MP-45779 reads Active threats if still unresolved, MP-13610 reads Agent faulty, and CHB-40 fails about 140 (from 163), because laptops quiet for 7 to 13 days go purple instead of failing.

## Notes
- On the chain: an API change (the status). Stacked on COM-2542, which brings the limits and removes CHB-40's own.
- SentinelOne appears to drop a device after about 21 quiet days, so a lost laptop goes Protected, purple, Unknown, then "No EDR".
- **What was corrected on production, 12 Dec 11:19** (configuration only, approved by Steve): the feed filled Protected from SentinelOne's `isActive`, which is true only while the laptop is online. It now uses the agent's operational state ("na" is normal; anything else, or decommissioned or uninstalled, is No), and shows "Agent state" and "Online when read" as facts. CHB-40 went from 589 to 163 of 1,133 failing: 124 not in SentinelOne, 36 not heard from in 7 days, 2 with active threats, 1 faulty.