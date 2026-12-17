---
id: 01MA2HH7TCEZVSRA3FK9AE2GQT
created: 2026-12-17T17:41:53.100606Z
updated: 2026-12-17T21:28:56.879039Z
type: task
title: 'Software: the operating systems on devices reach Discovered ▸ Software and the register (e.g. Windows 11 Enterprise 26H2), with how many devices run each'
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2603
sprint: szastez
comments:
- id: 01MA2R0NH5CBJ52A37RBJFNFTH
  author: Steve Vine
  at: 2026-12-17T19:35:10.117218Z
  text: |-
    Done: merged in PR #2591 (54d282909).

    What changed
    - Discovered ▸ Software now lists the operating systems on devices, beside those on servers. Each device counts once.
    - Where a device doesn't say, the row says so: "Release not known", "Edition not known" or "Version not known".
    - macOS shows no support dates, because Apple publishes none.
    - A row that is only "Windows" or "macOS", with nothing more known, can't be added to the register.
    - Entries already in the register are matched, not listed again. On production, SFT-123 and SFT-124 should match.

    Worth knowing
    - The counts fill in after the next feed run or directory sync, not at once.
    - Migration 1044. ADR 0195 amended.

    Not on staging yet: it goes with the rest of the batch. My browser pass follows then.
- id: 01MA2YH09FFZVSNEEJJHS08Z89
  author: Steve Vine
  at: 2026-12-17T21:28:56.878826Z
  text: |-
    Pre-UAT: Passed on staging (0cfe80ff2), E2E Test Company, 17 Dec 2026, with one question for you.

    1. With device software shown, Discovered > Software lists the devices' operating systems: Windows 10, Windows 11, macOS 14 and macOS 15, each release inside its product.
    2. The counts match Inventory > Devices: Windows 11 Enterprise 24H2 on 24, Enterprise 23H2 on 4, 24H2 with no edition on 2, Windows 10 Pro 22H2 on 1, macOS 15 on 4, macOS 14 on 1 (36 in all).
    3. Support dates differ by edition: Enterprise and Pro releases end on different days.
    4. Compass made one register entry for Windows 11 Enterprise 23H2 (SFT-55) when a technology asset took that release from its device. It already lists the 4 devices that run it, so assets and devices share one entry.

    Question: where a device doesn't say its edition, Compass shows the earlier (Pro) end date and labels it "edition not known". That is the rule we agreed for Devices (the shorter, safer date), but this task says no dates are guessed. I've left it on the safer date. Say if you would rather it showed no date.

    Found: two "24H2" dates showed on one row without saying which edition each was for. Fixed in COM-2607.

    Screenshots: ~/compass-uat/sprint-141/COM-2603/
assignee: steve
label:
- improvement
priority: high
task_status: review
---
Found by Steve testing Inventory on production (v0.51.0), 2026-12-17: "there is no Windows 11 Enterprise at all despite most of the devices using it."

## What's wrong
A device's apps reach Discovered ▸ Software, but its operating system doesn't. Inventory ▸ Devices shows "Windows 11 Enterprise 26H2" for a laptop, yet that never becomes a row to add, so the Software register can't say which desktop systems the company runs, how many devices are on each, or when support ends.

Until today the only desktop entry was "Windows 11 Pro" with no version, typed in from the old asset register.

## What people see after the fix
- **Discovered ▸ Software lists each operating system found on devices**, one row per system, edition and release, with how many devices run it. For example:
  - Windows 11 Enterprise 26H2
  - Windows 11 Pro 25H2
  - macOS 27
- For Windows 10 and 11, the fields are **Title** Windows 11, **Edition** Enterprise, **Version** 26H2. For a Mac, Title macOS and Version its major version.
- Support dates are filled in and stay current, as for servers. Enterprise and Pro have different dates for the same release.
- An entry already in the register with the same title, edition and version is matched by itself, not offered as new. It then follows the published dates.
- The entry's page names the devices, and the count follows as devices move to a newer release.
- Operating systems on devices are **shown** by default in Awaiting a decision, even though other device-only software is hidden since COM-2597. There are only a few, and each needs a decision. *(Claude's assumption.)*
- Where the edition or release isn't known, the row says so ("Windows 11 Enterprise, release not known") and no dates are guessed.
- Phones and tablets are left out. *(Claude's assumption.)*

## Done when
- [ ] Every Windows and macOS system shown under Inventory ▸ Devices for a workstation is on a row in Discovered ▸ Software or in the register
- [ ] Windows 10 and 11 rows are split by edition and release, in the right fields
- [ ] The device count on a row agrees with Inventory ▸ Devices
- [ ] Support dates are filled, and differ between Enterprise and Pro
- [ ] A typed entry with the same title, edition and version (SFT-123, SFT-124 on production) is matched, not duplicated
- [ ] A device that moves from 25H2 to 26H2 moves from one count to the other at the next run
- [ ] One device counts once, however many sources report it
- [ ] Software rules and Polaris see these rows like any other software

## Notes
- The readings exist: `core/inventory_device_systems.py` settles one system per device across its sources (family, major, edition, release). `core/device_software.py` records only each sighting's app list. Use the settled reading per device, not each sighting, or a laptop seen by three sources could be counted under two systems.
- Keys and dates exist: `os_names.windows_client_key` (`os:windows:11-26h2-enterprise`) and `lifecycle._windows_client_cycle`. macOS has no key or catalogue product yet. LTSC editions are told apart by `device_edition`, not `windows_edition`.
- The same key is used by a technology asset linked to its Entra ID device (COM-1762), so both must land on one entry.
- ADR 0195 §7 covers device apps only, and ADR 0108 says desktops are never listed: that is about machines as resources, but record this as an amendment.
- A migration may not be needed; check whether the rows are stored or read from the fleet. If one is, or the API changes, it's on the chain.
