---
id: 01MA53G9CWBYET68MW0MKC2A3X
created: 2026-12-18T17:34:25.180527Z
updated: 2026-12-18T19:28:48.219018Z
type: task
title: 'Discovered ▸ Software, Devices only: apps that come with Windows and macOS, phone apps, websites and code-only Store apps are hidden, so the list holds software someone chose to install'
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2627
sprint: szastez
comments:
- id: 01MA574FFC4B9P8D08DB89AN2Z
  author: Steve Vine
  at: 2026-12-18T18:37:52.492041Z
  text: |-
    Done in PR #2619, merged as ea3a7e954. No migration.

    What people see:
    - Devices only no longer lists the apps Windows comes with: Photos, Paint, Notepad, Calculator, Solitaire, 3D Viewer, Bing Weather, Cortana, Quick Assist, Snipping Tool, Clock, Camera, Media Player, Phone Link, Mail and Calendar, Clipchamp, Windows Terminal, Dev Home and the rest. Nor does it list the apps every Mac comes with: Safari, Activity Monitor, Mail, Disk Utility, Terminal, Time Machine and so on. They count with "parts of the system" and come back with the existing switch. Apple's optional apps (Pages, Keynote, GarageBand, Xcode) stay listed.
    - Websites saved as apps (outlook.office.com, outlook.cloud.microsoft, teams.microsoft.com, www.msn.com, "Outlook (PWA)") and Store apps known only by a code (DC5C6510.2032887045529, Microsoft.6365217CE6EB4, SynapticsIncorporated…, a bare GUID) are hidden the same way. No device feed gives a code's display name, so codes are hidden as unidentifiable, and the code stays the name in the device's own window. "monday.com" and app IDs like org.mozilla.firefox stay listed.
    - Phones: software found only on phones and tablets is left out of the list while it awaits a decision, Devices only included. A new Found in ▸ Phones choice, with its count, shows it. A phone's own window still lists everything. The Actions count leaves phones out too.
    - Anything already added, matched or discarded stays listed under In Inventory or Discarded, without the switch. Keys don't change, so the register and its counts don't change.
    - Polaris's Discovered list matches the screen and can ask for found_in "phones".

    Production: each device's list is re-tidied at its next read, because the "part of the system" flag is in the device's digest. So expect the drop in Devices only after the next Devices feed run, not straight away.

    Checks: 92 related integration tests (including a new end-to-end test of Devices only, the switch, Phones and the Actions count), the unit suite (6,091) and the frontend tests pass, and ruff, mypy, tsc and eslint are clean.
- id: 01MA5A1QJVSBK3ZF1383FQ24M4
  author: Steve Vine
  at: 2026-12-18T19:28:48.218826Z
  text: |-
    Pre-UAT: Couldn't check the main change on staging (no matching data). What could be checked passed. Staging d30745452 (Browser smoke 43/43), E2E Admin A, E2E Test Company.

    Steps: Inventory ▸ Discovered ▸ Software, Found in menu, then Devices only.

    Seen:
    - Devices only still lists everything real E2E has: 7-Zip, Google Chrome, Java 8, macOS, Microsoft 365 Apps for enterprise, Windows 10 and Windows 11. Nothing real was hidden by mistake.
    - "Hide operating-system parts" is on by default and the counts agree (7 products, 10 versions).

    Couldn't check:
    - Windows' and the Mac's own apps (Photos, Calculator, Safari…), websites saved as apps, code-only Store apps and phones. E2E's fake Intune lists none of them, its Macs list no software, and it has no phones.
    - Found in ▸ Phones isn't offered on E2E. Like the menu's other choices, it only appears once something is found there.

    Steve, on production (moneypenny) after the next Devices feed run:
    - Devices only no longer lists Photos, Paint, Notepad, Calculator, Solitaire, 3D Viewer, Bing Weather, Cortana, Quick Assist, Activity Monitor, Safari, Mail or Disk Utility.
    - Turning off "Hide operating-system parts" brings them back.
    - Found in ▸ Phones lists the Samsung/Android apps.
    - outlook.office.com, teams.microsoft.com and DC5C6510.2032887045529 are gone from the default list.

    Screenshot: ~/compass-uat/sprint-141/COM-2627/.
assignee: steve
label:
- improvement
priority: medium
task_status: review
---
Found by Steve testing Inventory on production (v0.52.0), 2026-12-18. The full read of moneypenny's Devices only list (all 28 pages) found 1,390 products awaiting a decision. Of the 280 products on 10 or more devices, about half are things nobody chose to install.

## What's wrong
COM-2598 hid Windows' runtime pieces (VCLibs, codecs, themes and so on) and some Android system parts. The apps Windows and macOS ship with, and other noise, still come through as software to decide about:

- **Windows' own apps (about 60):** Photos (1,100 devices), Paint, Notepad, Snipping Tool, Calculator, Clock, Camera, Sound Recorder, Media Player, Sticky Notes, Phone Link, Get Help, Tips, Feedback Hub, Bing News, Weather and Search, Solitaire, Films & TV, Maps, People, Mail and Calendar, Cortana, Mixed Reality Portal, Paint 3D, 3D Viewer, Mobile Plans, Microsoft Family, Wallet, Messaging, Dev Home, Clipchamp, Quick Assist, Windows Terminal, Edge Game Assist and so on.
- **macOS's own apps (about 70):** Activity Monitor, Safari, Mail, Calculator, Disk Utility, Terminal, Time Machine, Accessibility, Launchpad, Boot Camp Assistant and so on, all on the same 19 Macs. Mac apps are never treated as part of the system today.
- **Phone apps (about 130):** Samsung, Pixel, Nothing and Android apps (Samsung Push Service, Nothing Launcher, Google Play Store, Android System WebView, TalkBack…), many with Portuguese names (Acessibilidade, Contatos). Phones are sending their apps in as device software.
- **Websites installed as apps:** outlook.office.com, outlook.cloud.microsoft, outlook.office365.com, teams.microsoft.com, www.msn.com, Outlook (PWA), Teams (PWA).
- **Store apps that show only as a code (18):** DC5C6510.2032887045529 (326 devices), Microsoft.6365217CE6EB4 (89), SynapticsIncorporated.241916F58D6E7, 1424566A.147190DF3DE79, 0BF99681-825C-4B2A-A14F-2AC01DB9B70E. Nobody can tell what these are.

## What people see after the fix
- Discovered ▸ Software (Devices only) no longer lists the apps that come with Windows or macOS. They're counted with "parts of the system", like a Linux server's own packages: hidden by default, with the existing switch to show them.
- **Phone apps** are left out of the Software list by default, with a "Phones" choice to see them. They still show in the phone's own device window. *(Assumption: the register is for software on computers and servers, and phone apps are managed through Intune app policy, not the register.)*
- **Websites installed as apps** (a PWA, or a name that is a web address) are hidden in the same way, because they aren't installed software. A person can still show them.
- **A Store app that shows only as a code** gets a real name where the device's feed gives one (its display name), the way COM-2598 did for Mac and Store apps. Where no name is known, it's hidden as unidentifiable, with the code kept in the device's window.
- Anything hidden still counts on the device's own window, and nothing already decided changes. An app someone has already added or matched stays where it is.
- On moneypenny, the Devices only list drops by roughly 280–300 products, and the products on 10 or more devices drop from 280 to about 150.

## Done when
- [ ] On production, Devices only no longer lists Photos, Paint, Notepad, Calculator, Solitaire, 3D Viewer, Bing Weather, Cortana or Quick Assist, nor Activity Monitor, Safari, Mail or Disk Utility. They show with the "parts of the system" switch.
- [ ] Phone apps are out of the default list and shown under Phones. A phone's own window still lists them.
- [ ] outlook.office.com, teams.microsoft.com, www.msn.com and the PWA entries are hidden by default.
- [ ] DC5C6510.2032887045529 and Microsoft.6365217CE6EB4 either show a real name or are hidden as unidentifiable.
- [ ] Nothing already added, matched or discarded changes. The Software register's counts don't change.
- [ ] Polaris's Devices only list (inventory_list_software_suggestions) agrees with the screen.

## Notes
- `core/discovery/software_names.py` `is_system_part()`:
  - `platform == MAC` returns False outright;
  - `_WINDOWS_PARTS` covers runtimes, codecs and themes but not inbox apps. Add a named list of Windows inbox app package names (Microsoft.Windows.Photos, Microsoft.WindowsCalculator, Microsoft.MicrosoftSolitaireCollection, Microsoft.BingWeather, Microsoft.Paint, Microsoft.WindowsNotepad…) and of Apple's bundled apps (publisher Apple, or `/System/Applications` / com.apple.* bundle IDs where the feed gives them).
- The `os_package` digest already rewrites a device's list when the naming rules change (COM-2598), so a rule change needs no migration for the flag itself.
- Phones: the device's platform (Android or iOS) is known on the sighting (`platform=ANDROID` is passed in). Hiding "phone" software is a view choice in `software_view.py` / `software_products.py`, not a discard.
- **Keep Windows-only security-relevant inbox tools visible?** Quick Assist is a remote-control tool, but it ships with Windows and can't be removed per user. Hiding it is fine; the IT Acceptable Use Policy is applied by Intune, not by this list.
- No per-service logic (ADR 0147 §9): these are rules about Windows, macOS and Android, not about Intune or Jamf.
- Independent (no migration expected, no API change beyond an optional "phones" filter value; if that's added, it's on the chain).
- Related: COM-2598 (first pass), and the duplicate-names task logged alongside this one.
