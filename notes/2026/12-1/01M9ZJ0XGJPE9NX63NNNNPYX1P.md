---
id: 01M9ZJ0XGJPE9NX63NNNNPYX1P
created: 2026-12-16T13:52:43.538706Z
updated: 2026-12-16T17:17:47.341586Z
type: task
title: 'Asset Vulnerabilities tab: the Instance filter offers gone machines, choosing one fails with "Couldn''t load its vulnerabilities", Clear filter doesn''t recover, and a reload signs you out'
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2578
sprint: szastez
comments:
- id: 01M9ZPC9PWSHW6BWC0VP4EJ1CC
  author: Steve Vine
  at: 2026-12-16T15:08:50.780613Z
  text: |-
    Done — merged in PR #2569. Going to staging with COM-2576.

    **Why it failed** (from production's logs): choosing an instance on AST-183 (6,944 vulnerabilities) fired four reads at once: the list, two sets of counts and the machine list. Each worked out every vulnerability's machines on its own, and both API pods died and restarted (13:48–13:50). That's why:
    - the list showed "Couldn't load its vulnerabilities";
    - Clear filter couldn't bring it back, because the API was down;
    - the reload sent you to sign in: the sign-in check failed, and the page took any failure for "signed out".

    What people see now:
    - **Fast, and once:**
      - an asset's machines are worked out once and shared by everyone's reads while nothing changes;
      - on a test asset the size of AST-183, the list went from 5.9 s to 0.2 s and the counts from 12.5 s to 0.5 s.
    - **Live machines only:**
      - the Instance filter and column offer live machines and Whole system;
      - a vulnerability found only on a gone machine reads Whole system;
      - an old link naming a gone machine (or one the asset never had) opens the whole list, with nothing chosen;
      - Polaris refuses a gone machine by name and lists the live ones.
    - **Recovering:**
      - a failed list shows Try again;
      - if Compass can't be reached, the page says so, with Try again, and tries by itself every 5 seconds. It never sends a signed-in person to the sign-in page; only a real "not signed in" does that.

    **One thing to know for the count check:** many of AST-183's vulnerabilities on the gone connectors are also seen by AWS, as well as Version match. COM-2576 closes the Version match side. The AWS side closes only when AWS stops reporting the terminated instances. Until then they stay open and read Whole system.

    Checks:
    - new integration tests (gone or unknown machine ignored; findings only on a gone machine read Whole system; machine list without gone ones; a new finding shows at once; Polaris refusal);
    - new page tests (old link opens the whole list; Try again; unreachable instead of sign-in);
    - backend unit suite 5,864, register and Polaris suites 55, front end 6,359 pass;
    - no API change; CI green.
- id: 01M9ZQZ8TBTHBJKX88WKA3F91H
  author: Steve Vine
  at: 2026-12-16T15:36:41.035646Z
  text: |-
    Pre-UAT on staging (e47d21047, 16 Dec ~15:40, deploy, smoke and Browser smoke green), as E2E Admin A in E2E Test Company. Screenshots in ~/compass-uat/sprint-141/COM-2578/.

    **Passed: an old address naming a machine opens the whole list.** AST-69 srv-rig-ubuntu ▸ Vulnerabilities, opened with an instance in the address that the asset never had. It shows the full list (1–50 of 59), no error, and no Clear filters because nothing is chosen. (01)

    **Passed: a reload never signs you out.** I made the sign-in check fail with a 502 in my browser only, then reloaded. The page stayed on the asset and said **"Compass can't be reached just now"**, with Try again; it did not go to the sign-in page. Once the check answered, Try again brought the list back, still signed in. (02, 03)

    **Passed: a failed list offers Try again.** I made the first list read fail. It showed "Couldn't load its vulnerabilities." with **Try again**, which brought back 1–50 of 59. (04, 05)

    **Passed: Polaris refuses a machine that isn't the asset's.** Asked for srv-rig-ubuntu's vulnerabilities on "old-gone-machine", it answered: "'old-gone-machine' is none of its machines. They are: srv-rig-ubuntu (Server agent · Server agent)."

    **Couldn't check: the Instance filter lists live machines only, and choosing each works.** None of E2E Test Company's 43 technology assets has more than one machine, and only discovery can mark a machine gone, so there's nothing on staging to show it. The tests cover it. **Steve, after the release, on production:** AST-183 Twingate Connectors ▸ Vulnerabilities ▸ Instance should list the 9 live connectors and Whole system, with no Gone ones. Each should open quickly (well under a second) with a list or "No vulnerabilities match", and Clear filters and a reload should both work.

    **Couldn't check: AST-183's open count equals its live machines plus Whole system.** That's production only. It also needs COM-2576's first hourly run after the release. One thing to expect: findings AWS still reports on the terminated connectors stay open until AWS stops reporting them, and they read Whole system.
- id: 01M9ZXRCYDG62D6D2K473GSPGT
  author: Steve Vine
  at: 2026-12-16T17:17:47.34136Z
  text: '16 Dec: Steve confirmed production is on v0.50.0 and the Vulnerabilities tab now shows correctly.'
assignee: steve
label:
- bug
priority: high
task_status: review
---
Found by Steve testing v0.49.0, 16 Dec 2026 (COM-2575). Related: **COM-2576** (Version match never closes a finding on a gone server).

## What happens
1. Inventory ▸ Technology ▸ **Twingate Connectors** (AST-183) ▸ **Vulnerabilities** tab ▸ open the **Instance** filter.
2. The list offers machines marked **Gone**, and they're most of it: 15 of the 24 attached machines are connectors replaced on 11–13 Dec.
3. Choose a gone instance. The list is replaced by **"Couldn't load its vulnerabilities."**
4. **Clear filter** leaves the same error.
5. A browser **refresh** drops Steve back to the **sign-in** page.

## What's wrong
- **Gone machines don't belong in the filter.** A machine that no longer exists isn't something to work on. (COM-2575 listed them on purpose, with "Gone", while open findings named them. Steve's call: they go.)
- **Choosing an instance breaks the tab**, and clearing the filter doesn't recover it. Every filter must either work or show "No vulnerabilities match", never an error that sticks.
- **A reload signs you out.** That is never the answer to a failed list. Find why: the request that failed, what the reload sent, and whether a sign-in really expired or an error was mistaken for one.
- **The underlying issue:** the vulnerabilities on the gone connectors are still **open**, and they count in the asset's open total, the tab count, the Overview tile and the register. COM-2576 closes Version match findings on gone servers. This task checks that, once it has run, nothing open is left only on gone machines.

## What people see after the fix
- The Instance filter lists **live** machines only, by name and where, plus **Whole system**. A gone machine isn't offered. An old address with a gone machine's instance in it lands on the unfiltered list with the filter cleared, without an error.
- Choosing any instance shows that machine's open vulnerabilities, or "Nothing open on this machine."
- **Clear filter** always brings the list back, whatever went before.
- A reload of any filtered address shows the same list, still signed in.
- The **Instance** column names live machines only. A finding seen only on gone machines, if one is still open, reads **Whole system**, not a gone name.
- With COM-2576 in place, AST-183's open count is the findings on its 9 live connectors (plus any whole-system ones). The 15 replaced connectors add nothing.

## Done when
- [ ] On production, AST-183's Instance filter lists the 9 live machines and Whole system, no Gone ones.
- [ ] Choosing each of them shows a list or "Nothing open on this machine", never an error. Clear filter and a reload both work, and you stay signed in.
- [ ] An old `?instance=` address naming a gone machine opens the unfiltered list.
- [ ] After COM-2576 has run, AST-183's open count equals the sum over its live machines plus Whole system. No open finding names only gone machines. The register filtered to the system agrees.
- [ ] The Polaris vulnerabilities tool rejects or ignores a gone instance the same way (no error).
- [ ] Tests: the instance list without gone machines; a gone or unknown instance in the address; the filter error clears on Clear filter; a failed list read doesn't sign anyone out.

## Notes
- Code:
  - `core/vulnerabilities/instances.py`: `instances_of` returns "every machine attached to the asset, live or gone", and `instance_for` prefers live but falls back to gone. Offer live only, and attribute to live only.
  - `GET /vulnerability-systems/{id}/instances`.
  - `vulnerabilities/hooks.ts:417/450/489` (the error message).
  - The tab's filter state: an errored query must re-run when the filter is cleared.
  - The app's handling of a failed read on reload: what sends it to sign-in.
- Check the API's log for the failing request: whether a gone instance's id gives a 4xx or 5xx, and why.
- Build with or straight after **COM-2576**, so the count check can pass.
