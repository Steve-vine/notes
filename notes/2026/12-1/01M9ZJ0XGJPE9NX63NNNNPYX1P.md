---
id: 01M9ZJ0XGJPE9NX63NNNNPYX1P
created: 2026-12-16T13:52:43.538706Z
updated: 2026-12-16T14:04:47.191177Z
type: task
title: 'Asset Vulnerabilities tab: the Instance filter offers gone machines, choosing one fails with "Couldn''t load its vulnerabilities", Clear filter doesn''t recover, and a reload signs you out'
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2578
sprint: szastez
assignee: steve
label:
- bug
priority: high
task_status: active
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
