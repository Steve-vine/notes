---
id: 01MA6RTN6RWD7VQBF977V388NV
created: 2026-12-19T09:06:19.480928Z
updated: 2026-12-19T12:16:15.252347Z
type: task
title: '"Windows Unknown" leaves Discovered ▸ Software: a device that doesn''t say its Windows version reads "Not known" on its own page, and an empty duplicate sighting adds nothing'
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2638
sprint: szastez
comments:
- id: 01MA6S28Q5XYDY6ERXQYFX2YM6
  author: Steve Vine
  at: 2026-12-19T09:10:28.837351Z
  text: 'Production fixed by hand (19 Dec, at Steve''s request): DEV-2116 has been merged into DEV-724 (MP-94206), and "Windows Unknown" no longer appears in Discovered ▸ Software. The code change is still needed for the next laptop like this. The merged device now also shows "Operating system otherwise: Windows Unknown (Automox · Devices, never seen)". A sighting that has never reported shouldn''t raise a disagreement either; that''s covered by the third "Done when" point.'
- id: 01MA71J2PS6CJS2Y40J25XVFQ5
  author: Steve Vine
  at: 2026-12-19T11:38:55.577509Z
  text: |-
    Done: PR #2631 merged to main.

    What changes
    - No more "Windows Unknown" row. Automox sends some devices as "Windows" with version "Unknown". A version with no number in it is now treated as not reported. A device the tools name only as Windows or Mac now reads "Windows · version not known" / "macOS · version not known", one line each, instead of a made-up version.
    - Those "version not known" lines are left out of Discovered ▸ Software's operating-system rows, so they don't ask anyone to record a Software entry for an OS nobody named.
    - A sighting that has never reported (no last seen, no serial, no user) doesn't add a line beside a device that has reported. On its own it still counts, so a device with only one record keeps its OS.
    - Polaris says which sources the operating system came from.
    - ADR 0200 amended; change-log lines added.

    Checks: backend unit suite 6152 passed; device and fleet integration tests passed; ruff, mypy strict and the OpenAPI drift check clean.

    To verify on staging: Inventory ▸ Devices: filter by operating system. There's no "Windows Unknown" any more, and a device whose tool sends no version reads "Windows · version not known". Discovered ▸ Software: no Windows/Unknown row.
- id: 01MA73PDWM2PTWYERXDK09QZKP
  author: Steve Vine
  at: 2026-12-19T12:16:15.252117Z
  text: |-
    Pre-UAT: **Passed** as far as staging can show (staging 40ce27706, E2E Test Company, as E2E Admin A).

    Steps and what I saw:
    - Inventory ▸ Devices (All, 36). Every device's OS reads a full release: Windows 11 Enterprise 24H2 / 23H2, Windows 11 24H2, Windows 10 Pro 22H2, macOS 15.2 / 14.7.1. The OS filter lists those six, with counts adding up to 36. There's no "Windows Unknown".
    - Single-source devices (E2E-LT-08 and -29 from Intune only, LT-16 from Automox only) and the duplicate-sighting pairs (LT-09, LT-27) still show their OS. Narrowing the never-reported rule broke nothing.
    - Discovered ▸ Software has three operating-system rows: macOS (2 versions, 14 to 15), Windows 10 Pro 22H2, and Windows 11 (2 versions). No "Unknown" row and no bare "Windows".
    Couldn't check here: none of the fake devices sends "Windows" with version "Unknown", or a never-seen duplicate like DEV-2116. So "Windows · version not known" itself is shown by the tests, not on staging. On production after release: the next laptop like MP-94206 reads "Windows · version not known" on its page and in the OS filter, and Discovered ▸ Software gets no row for it.
    Screenshot: ~/compass-uat/sprint-141/COM-2638/01-devices-os-filter.png
assignee: steve
label:
- improvement
priority: medium
task_status: review
---
Found by Steve on production after v0.53.0 (19 Dec 2026). Follow-up to COM-2611, which moved "Operating system not known" for servers onto the technology asset, but on purpose left a device's bare "Windows" / "macOS" row in Discovered ▸ Software.

## What's wrong
Discovered ▸ Software ▸ Awaiting a decision still lists **"Windows Unknown"** (Microsoft, Operating system, Devices, on 1 device). It isn't something anyone can decide on:
- It **can't be added**. Compass refuses to add gap rows.
- Its three **suggestions are guesses at a release**: Match with SFT-26 Windows 11 Pro, SFT-127 Windows 11 22H2, SFT-137 Windows 10. Taking any of them would record a version nobody reported.
- So the list never reaches zero, which is the same complaint COM-2611 fixed for servers.

On production the one device is **MP-94206**, and Devices has it twice:
- **DEV-724 MP-94206** is the real laptop (J-Passey, serial JQPYS34). Entra ID, Intune and Automox all say Windows 11 Enterprise 25H2, and it was seen yesterday.
- **DEV-2116 MP-94206** is a second Automox record under the same name. It has never been seen, has no serial and no user, and says only "Windows". It's the whole source of the row. Compass already offers "Same device as DEV-724?".

So this "Windows Unknown" is an empty duplicate, not a laptop whose version is genuinely unknown. A real laptop that doesn't report its release would land here the same way, though.

## What people see after the fix
- **Discovered ▸ Software no longer lists "Windows Unknown" or "macOS Unknown".** It only lists software with a version someone can decide on.
- **The device says it on its own page.** Its Operating system reads "Windows · version not known" (or "macOS · version not known"), with the source that said it. Devices can be filtered to these, like Technology Assets' "Operating system: Not known" from COM-2611.
- **A sighting that has never reported adds nothing.** A record with no last-seen date, no serial and no user doesn't put an operating system into Discovered, Software counts or patch status. It still shows on the device, and as a "Same device as …?" suggestion, so it can be merged or dismissed.
- **No suggestion guesses a release** for a device that didn't report one.

## Done when
- [ ] On production after release, "Windows Unknown" is gone from Discovered ▸ Software (Awaiting, In Inventory and Discarded), and the count for Software can reach 0.
- [ ] A device that reports Windows with no version shows "version not known" on its page, and the Devices filter finds it.
- [ ] DEV-2116-style never-seen sightings don't create a Discovered row. They're still offered for merging with the device of the same name.
- [ ] Counts that used the row (Overview, Software support) still count those devices, as devices whose version isn't known.
- [ ] Polaris's device list says "version not known" with the source.

## Notes
- Today the row is made in `core/device_system_software.py` `of_reading()`: Windows with no major version gives `os_names.WINDOWS_NOT_KNOWN` ("Windows"), and macOS with no version gives `MACOS_NOT_KNOWN`. `core/discovery/software.py` `_GAPS` stops adding them, and `core/inventory_devices.py:419` also knows them. COM-2611 (ADR 0200) kept them; this reverses that call for devices, so amend ADR 0200 rather than writing a new decision.
- The suggestions come from the generic name matching. Gap rows should get none.
- Production to-do for Steve, separate from the code: merge DEV-2116 into DEV-724 (Devices ▸ Same device as …), or delete the stale MP-94206 record in Automox. Either should remove today's row without waiting for this task. Not done; asked in the conversation.
- Likely **independent** unless a "version not known" filter needs a new API parameter. If it does, it joins the end of the chain.
- **Don't start yet**: Steve says no coding on new sprint 141 tasks until he gives the word (19 Dec).