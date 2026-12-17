---
id: 01MA2EA8KGQ3TGSGZ8BMRNW9M8
created: 2026-12-17T16:45:38.800443Z
updated: 2026-12-17T21:28:03.768254Z
type: task
title: 'Discovered ▸ Software: software found only on devices is kept apart from servers'' software, and a rule can say "found on Devices" or "only on Devices"'
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2597
sprint: szastez
comments:
- id: 01MA2GVJB1BZKAXJ2F22Y3GGJ2
  author: Steve Vine
  at: 2026-12-17T17:30:02.976924Z
  text: |-
    Done (PR #2586, merged to main; on staging with the sprint's next deploy).

    What people see:
    - Discovered ▸ Software, Awaiting a decision leaves out software found only on devices. The list says how much was left out, with a switch to show it.
    - Found in has a new choice, Devices only.
    - A rule can be for Devices, or for Devices only.
    - Polaris lists, counts and drafts rules the same way.
    - In Inventory and Discarded still list everything, wherever it was found.

    ADRs 0192 and 0195 amended. API change, no migration.
    Tests: backend unit suite and the discovery/rules integration tests, plus the frontend suite, all passed in CI.
- id: 01MA2YFCDRFBJHNYABNKQ2KNMX
  author: Steve Vine
  at: 2026-12-17T21:28:03.768059Z
  text: |-
    Pre-UAT: Passed on staging (0cfe80ff2), E2E Test Company, 17 Dec 2026.

    1. Opened Inventory > Discovered > Software. Software found only on devices isn't listed; a line says "4 found only on devices hidden". Clicking it lists only those.
    2. New rule: Found in now offers "Devices" and "Devices only", and the window says what "Devices only" leaves alone.
    3. Made a rule for Google Chrome, Devices only, Discard. The preview named Chrome 131 on 28 devices and nothing else.
    4. Applied it: Chrome moved to Discarded with the rule's name. Deleted the rule, restored Chrome: back to waiting.
    5. The Discovered tab and the Awaiting a decision count agree (48).

    Screenshots: ~/compass-uat/sprint-141/COM-2597/
assignee: steve
label:
- improvement
priority: high
task_status: review
---
Asked for by Steve after a review of production's Discovered software, 17 Dec 2026. First of three related tasks (this one, hiding phone and Windows parts, and one decision per product).

## What's wrong
Production has 4,035 pieces of software awaiting a decision, and 3,629 of them (about 90%) are found on devices: laptops, Macs and phones. The software on servers, which is what most needs a decision, is buried. SQL Server 2012 (out of support, on 2 technology assets) sits in the same list as phone ringtone services.

Rules can't help either:
- The rule form's **Found in** offers Server agent, AWS, Azure, Google Cloud, Directory and A Collection integration, but **not Devices**, although the list's own Found in filter does.
- "Found in" means *includes*, so there is no way to say "only on devices". A rule for devices would also file software that is on servers too.
- Polaris can't draft a rule for devices' software.

## What people see after the fix
- Discovered ▸ Software opens on software found on **technology assets** (including anything that's on devices as well). Software found **only on devices** is one click away, with its own count, so both numbers are always visible and nothing is silently hidden.
- The rule form's Found in includes **Devices**, and a rule can be limited to software found **only** there.
- The preview, the rule's description in the list and Polaris's rules all say the same thing in the same words.

## Done when
- [ ] The list opens without device-only software, and shows how many device-only titles there are and how to see them
- [ ] Software on both a technology asset and a device stays in the main list, still showing "on 2 technology assets · 37 devices"
- [ ] Counts elsewhere that say how much discovered software awaits a decision (the Discovered tab, Inventory ▸ Overview, actions) agree with the list, or say which part they count
- [ ] A rule can be made on screen for software found on Devices, and for software found only on Devices
- [ ] A rule for "only on Devices" never files software that is also on a technology asset; the preview shows this
- [ ] Software that is first seen on devices and later found on a server comes back to the main list if it is still awaiting a decision
- [ ] Polaris can list device-only software, see the number of devices, and draft, preview and add rules using both conditions
- [ ] A device's own page still lists all its software, whatever is decided here

## Notes
- The fixed list on screen is `FOUND_IN_OPTIONS` in `app/frontend/src/inventory/softwareRuleDraft.ts`. The rule preview already accepts `devices` as a source through Polaris's preview tool; the drafting tool does not.
- Grouping and `found_in` come from `core/discovery/software_view.py`; matching is in `core/discovery/software_rules.py`; the device source is `PROVIDER = "devices"` in `core/device_software.py`.
- Relevant ADRs: 0192 (software rules), 0195 §7 (device software). Amend by a new ADR if the default view or the rule conditions change what they decided.
- Probably on the chain (API change, possibly a migration if "only" is stored on the rule).
- Assumption: the default view hides device-only software rather than moving it to a separate tab. Either is fine if both counts stay visible.
