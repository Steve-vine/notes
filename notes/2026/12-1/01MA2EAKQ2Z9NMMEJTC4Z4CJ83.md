---
id: 01MA2EAKQ2Z9NMMEJTC4Z4CJ83
created: 2026-12-17T16:45:50.178413Z
updated: 2026-12-17T21:41:57.751269Z
type: task
title: 'Discovered ▸ Software: phone and Windows built-in parts are hidden by default, as Linux packages already are, and Store and Mac apps show their proper names'
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2598
sprint: szastez
comments:
- id: 01MA2KZYEGVYFANZ6ZG2GCVA0B
  author: Steve Vine
  at: 2026-12-17T18:24:52.176752Z
  text: |-
    Done, merged to main in #2589.

    - Discovered ▸ Software hides the parts of Windows and Android that come with the system, and says how many it hid. They can still be shown.
    - Store, Mac and Android apps go by the name a person knows, with "Listed as …" beneath giving the name the source uses. Searching finds either.
    - A Mac's built-in apps (Chess, Calculator) stay in the list: they are apps people can use, not parts of the system.
    - Earlier decisions (added, matched, discarded, rules) carry on, because nothing about how software is recognised changed.
    - Names on devices already read are tidied at each device's next read.

    ADRs 0114, 0192 and 0195 amended. Adds migration 1043. Not on staging yet: it goes with the rest of this round.
- id: 01MA2Z8TVQYQZH1D6450F4686Y
  author: Steve Vine
  at: 2026-12-17T21:41:57.751099Z
  text: |-
    Pre-UAT: Passed on staging (0cfe80ff2), 17 Dec 2026, with one small fix on its way (COM-2609).

    E2E Test Company:
    1. Discovered > Software says "276 operating-system parts hidden"; the switch shows them (324 products in all).

    Test Company, after its Intune read at 21:09 (E2E's fake devices only report ordinary applications, so the names had to be checked on real data):
    2. 96,332 device software rows now have a tidied name, 685 different ones. For example "Microsoft.YourPhone" reads "Phone Link", "Microsoft.ScreenSketch" reads "Snipping Tool", "Microsoft.WindowsCalculator" reads "Windows Calculator".
    3. 49,546 rows are hidden as Windows' own parts, such as VC Libs, the video extensions and the Xbox overlays.
    4. What was listed is kept beside each tidied name, so decisions already made still hold.
    5. About 20 rows still have raw names. They belong to five devices Intune hasn't reported since 14-15 Dec, so they'll change if those devices come back.

    Found: a version inside a package name lost its dots ("Windows App Runtime 1 8"). COM-2609 keeps them ("Windows App Runtime 1.8").
assignee: steve
label:
- improvement
priority: medium
task_status: review
---
Asked for by Steve after a review of production's Discovered software, 17 Dec 2026. Second of three related tasks.

## What's wrong
**Operating system parts are listed as if they were programs.** Compass already leaves out the packages a Linux distribution supplies (3,824 of them in production) and says how many it hid. Nothing does the same for phones or Windows, so production's list includes:
- **330** names starting `com.`, nearly all Android parts (overlays, carrier services, test tools)
- at least **230** more phone parts with ordinary names and no publisher: "Bluetooth MIDI Service 13", "FactoryTest", "Captive portal login 17", each in up to four Android versions and some in Portuguese as well as English
- **123** names starting `WindowsWorkload.`, parts of Windows' built-in AI
- **27** containing `MicrosoftWindows.`, and many of the **415** starting `Microsoft.`: themes, wallpapers, runtimes and add-ins

**Real apps have unreadable names.** Microsoft Store apps appear by package name, with a certificate ID as publisher ("89E2DF08.VPNUnlimited-SecurePrivateInternetConnect 9"). Mac apps keep ".app" ("Splashtop Streamer.app 3"), so they don't join the same product on Windows or its register entry: Splashtop Streamer is SFT-44 on 1,052 Windows devices, and a separate undecided item on 13 Macs.

## What people see after the fix
- Phone and Windows parts are left out of the list by default, counted, and can be shown, exactly as Linux packages work today.
- Store apps and Mac apps show the name a person would recognise: "VPN Unlimited", "Splashtop Streamer". The original name is still there to check.
- A Mac app joins the same product found on Windows, and the same register entry.

## Done when
- [ ] Android system parts and Windows built-in parts are hidden by default, with a count and a way to show them
- [ ] Real apps are **not** hidden. Check at least: Power BI Desktop, PowerShell, Company Portal, Slack, Pieces, WhatsApp, VPN Unlimited, TeamViewer, ngrok, Dropbox, Python
- [ ] When Compass can't tell whether something is a part or an app, it is shown, not hidden
- [ ] Mac apps lose ".app" and match the Windows title and register entry for the same product; Splashtop Streamer on Macs counts towards SFT-44
- [ ] Store apps show a readable name and publisher where known, and the package name where not
- [ ] Decisions already made (in inventory, discarded, rules) still hold after names are tidied
- [ ] A device's own page still lists everything installed on it
- [ ] Hidden parts don't trigger rules, suggestions or actions, the same as Linux packages

## Notes
- The existing mechanism is the `os_package` flag: set in `core/discovery/installed.py`, stored for devices by `core/device_software.py`, filtered in `core/discovery/software_view.py` (`os_packages_hidden`).
- Names are tidied in `core/discovery/installed.py`. Changing a name changes the key titles are grouped by, so existing decisions and register links need carrying over.
- **Keep it general** (ADR 0147 §9, COM-1696): decide from the platform, the name and the publisher, never from which service reported it.
- Phone parts mostly have no publisher, but so do some real apps (HandBrake, Linphone, balenaEtcher), so "no publisher" alone isn't enough. The device's platform helps.
- Odd names seen while reviewing, worth fixing here: "7-Zip edition) 26", "Windows App Runtime DDLM -x6", "Gpg4win () 5".
- Counts above are exact production figures from 17 Dec 2026, except the 230, which is a minimum.
- Probably on the chain (existing rows need updating).
