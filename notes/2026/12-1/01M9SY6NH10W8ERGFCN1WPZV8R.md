---
id: 01M9SY6NH10W8ERGFCN1WPZV8R
created: 2026-12-14T09:30:08.289468Z
updated: 2026-12-14T14:16:33.436346Z
type: task
title: 'Inventory ▸ Devices: one operating system name, whatever each source calls it ("Windows 11 Enterprise 21H2, build 22000.3260"), taken from the source that saw the device last'
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2548
sprint: sajrxtp
comments:
- id: 01M9TAW2D7NNJ0FA3AAKM0TW9N
  author: Steve Vine
  at: 2026-12-14T13:11:32.51972Z
  text: |-
    Merged to main in PR #2541. Not on staging yet.

    - Sources that agree are one line: "Windows 11 Enterprise 21H2, build 22000.3260" or "macOS 27.2.1". Where they differ, the source that saw the device last comes first and the others follow with their date. Hovering a badge gives its own words.
    - The list, its filter and sort, Polaris and CHB-42 all use the first line.
    - For one release, the higher build counts as the newer, whichever source saw the laptop last.
    - The list now names the edition, so a saved filter on "Windows 11 24H2" finds only laptops whose edition no source gives.

    Checked: 33 tests on the names, including MP-23680's and MAC-00013's values as you gave them, plus the fleet database tests and the window's tests.

    Not checked: the real MP-23680 and MAC-00013. That needs production.
- id: 01M9TEK3WW9N3CVRP6VPCHN5HD
  author: Steve Vine
  at: 2026-12-14T14:16:33.435972Z
  text: |-
    Pre-UAT on staging c2561d895, E2E Test Company: **Passed, with one defect** now in COM-2556.

    - E2E-LT-01, which its three sources each word differently, has one line: "Windows 11 Enterprise 24H2, build 26100.2605", badged with all three. The list reads "Windows 11 Enterprise 24H2".
    - E2E-MAC-01 reads "macOS 15.2".
    - **Defect:** the line under the name at the top of the device window still says "Windows 10.0.26100.2605". Fixed in COM-2556, not on staging yet.

    **Couldn't check:** sources that really disagree, as no device on staging has that. MP-23680 and MAC-00013 need production.

    Screenshots: ~/compass-uat/sajrxtp/COM-2548/
assignee: steve
label:
- bug
priority: medium
task_status: review
---
Found by Steve on production (v0.46.0), 14 Dec 2026, on MP-23680. Its window shows three operating systems for one laptop:

| Source | Says |
|---|---|
| Automox | Windows 10.0.22000 |
| SentinelOne | Windows 11 Enterprise 22000 |
| Intune and Entra ID | Windows 10.0.22000.3260 |

All three mean Windows 11 Enterprise 21H2. Windows 11 still calls itself 10.0 inside, and build 22000 or higher is Windows 11.

## What's wrong
1. **The device window shows each source's raw words**, so one version reads as three, and a Windows 11 laptop seems to run Windows 10. The list's column and the "Workstations run a supported operating system" check (CHB-42) already turn the build into "Windows 11 21H2".
2. **Entra ID's version is shown first, however old it is.** Seven of the ten Macs in a Jamf Pro preview on 14 Dec showed Entra ID's old version in Compass. MAC-00013 reads macOS 15.5, but Jamf Pro says 27.2.1. The same rule applies to Windows.
3. **Macs have three names:** Mac, MacOS and MacMDM.

## What people see
- **Device window:** one line where the sources agree: "Windows 11 Enterprise 21H2, build 22000.3260", badged with all its sources. A Mac reads "macOS 27.2.1".
- **Agreeing** means the same release, and the same build as far as each source gives it: 22000 and 22000.3260 agree. The fullest build is shown, and the edition comes from any source that gives one.
- **Where they really differ,** the source that saw the device last is shown first, and the others below it with their date: "macOS 15.5 (Entra ID, 9 Dec 2026)".
- **The list, its filter and sort, Polaris and the export** use the same name and the same source.
- **Hover** on a badge keeps the source's own words.
- A build Compass doesn't know reads "Windows 11, build 29000.1", with no release guessed.

## Done when
- [ ] MP-23680 shows one operating system line.
- [ ] MAC-00013 shows macOS 27.2.1 in the list and the window.
- [ ] CHB-42 judges the version from the source that saw the device last.
- [ ] A source that gives no version never beats one that does.
- [ ] Servers, phones and tablets read as they do now.
- [ ] Tests: bare build, full build, name only, editions, two sources a release apart, an old Entra ID version, the three Mac names, an unknown build.

## Notes
- Probably independent of the chain: no migration. If the window needs a new answer from the API, it joins the end.
- ADR 0147 §9: no service names in code. The rules work on operating system names and builds.
- The raw words stay stored as each source sent them. Only what's shown changes.
- Intune's "last seen" is its own sync date, so an old sync with a newer Entra ID sign-in could show the older build. Comparing builds for the same release (higher is newer) would settle most ties.
- Code: `core/inventory_fleet.py` (`first`, `windows`, `_windows_of`), `core/discovery/os_names.py`, `core/checks/devices.py` (`_support`), and on screen `devices/DeviceSources.tsx` (Operating system row) and `devices/DevicesTab.tsx` (`system`).
