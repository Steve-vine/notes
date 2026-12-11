---
id: 01M9J33H8RRVY8JPCZ9SRKGA9N
created: 2026-12-11T08:21:53.048029Z
updated: 2026-12-11T13:55:00.054841Z
type: task
title: 'Merge with another device…: two choices that read the same say what tells them apart (gone, last seen)'
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2530
sprint: sajrxtp
comments:
- id: 01M9JJPQWKWY3C3PEVX8D71KNM
  author: Steve Vine
  at: 2026-12-11T12:54:31.058867Z
  text: |-
    Merged 11 Dec 12:29 as 79f504402 (PR #2522). Not on staging yet; it goes with COM-2531 and COM-2533.

    What it does:
    - Look-alike choices name what differs. Two choices that still read the same after serial number and source now add "gone" or "last seen <date>", for example "E2E-LT-09 (from Fake SentinelOne (staging test, COM-2502), gone)". The source keeps its full name, so the brackets nest. The window's title, the merge sentence and the pills use the same naming, and so does each radio's spoken name.
    - Pills differ from their own row too. The two MAC-00001 rows now read "Same device as MAC-00001 (from Entra ID, last seen 10 Mar 2026)?" and "… last seen 25 Nov 2026)?". Where the name alone tells them apart, the pill stays short.
    - The window says which device stays, from both the pill and Merge with another device…: "This device, <name>, last seen <date>, stays, with its history, and <other> joins it." When a gone device's window picks a live one, the live one stays (COM-2511), and the sentence says so.
    - A stale record joining gets a warning. When the device joining is gone, or was last seen 30 or more days ago, an orange warning reads: "Its answers — managed, compliant, encrypted and the rest — will still count against this device, the worse answer winning. If it's an old registration, removing it at its source (for example, deleting the stale device in Entra ID) drops it at the next read instead. You can still merge."

    Tests (DevicesTab.test.tsx, fleetHooks.test.ts):
    - two same-named, same-source devices without serials, one gone, get different labels and spoken names;
    - the window names which device stays, from both entry points;
    - the warning shows at 30 days and not at 29, with the clock faked;
    - the MAC-00001 pills read differently.
    62 of 62 passed with screen-conventions.

    The staging Done-when follows once it's deployed.
- id: 01M9JNYWTSSRG2P1YMXEQ5XKSK
  author: Steve Vine
  at: 2026-12-11T13:51:23.993248Z
  text: |-
    Staging check passed on 424aee9b1 (11 Dec ~13:51, E2E Test Company, E2E Admin A). The deploy and its Browser smoke were green.
    - The two E2E-LT-09 rows' pills now differ: "Same device as E2E-LT-09 (serial number E2EX0009)?" and "Same device as E2E-LT-09 (from Fake SentinelOne (staging test, COM-2502) · Devices)?".
    - Pill → Merge…: "This device, E2E-LT-09 (from Fake SentinelOne …), last seen 11 Dec 2026, stays, with its history, and E2E-LT-09 (serial number E2EX0009), last seen 11 Dec 2026, joins it." There was no warning, as both are recent.
    - Merge with another device…, searching "E2E-LT-09": two different radio names, "E2E-LT-09 (serial number E2EX0009)" and "E2E-LT-09 (from Fake SentinelOne (staging test, COM-2502) · Devices, gone)". Picking the gone one gives the stays sentence and the orange warning "… is gone from every source", with "You can still merge".
    - Nothing was merged; I cancelled both windows.
    Screenshots: ~/compass-uat/sajrxtp/COM-2530/com2530-pill-merge.png and com2530-gone-warning.png.
- id: 01M9JP5FTPAQXM4MT0D5MK12JK
  author: Steve Vine
  at: 2026-12-11T13:55:00.054588Z
  text: |-
    Pre-UAT: Passed (testing session, staging 424aee9b1, 11 Dec ~13:52, E2E Test Company, E2E Admin A). This adds to the coding session's check, which covered the gone case.

    The stale warning for a record that's still present but old: Inventory ▸ Devices ▸ All, search "GooglePixel 10a". These are two Entra ID rows, last seen 17 Apr and 30 Nov.
    - The pills differ: "Same device as GooglePixel 10a (from Entra ID, last seen 17 Apr 2026)?" and "… last seen 30 Nov 2026)?".
    - From the 30 Nov row → Merge…:
      - The window says "This device, GooglePixel 10a (from Entra ID, last seen 30 Nov 2026), stays, with its history, and GooglePixel 10a (… 17 Apr 2026) joins it."
      - The alert reads "… was last seen 237 days ago", with the "will still count against this device … You can still merge" text.
    - From the 17 Apr row → Merge…: the 17 Apr row stays and the 30 Nov one joins. There's no warning, as expected for a recent record.
    - Nothing was merged; I cancelled both windows.

    Screenshots: ~/compass-uat/sajrxtp/COM-2530/com2530-stale-present-warning.png, com2530-recent-no-warning.png.
assignee: steve
label:
- bug
priority: low
task_status: review
---
Found in Claude's staging check of COM-2511 on staging 31446d289 (10 Dec, E2E Test Company, E2E Admin A). Screenshot: ~/compass-uat/sajrxtp/COM-2511/merge-window.png.

## What's wrong
On E2E-LT-09's window, Merge with another device… and a search for "E2E-LT-09" list two choices with exactly the same label: "E2E-LT-09 (from Fake SentinelOne (staging test, COM-2502))". Neither has a serial number and both come from the same source, so nothing else names them. Only the small line beneath differs ("Last seen 10 Dec 2026" against "Gone from every source"). On screen they can be told apart. A screen reader hears the same name twice, so someone could merge the wrong record. The same tie can show in the window's title once one is picked, and on two "Same device?" pills on one row (COM-2516).

## Added 11 Dec (Steve, from production)
Steve was merging duplicates on production. MAC-00001 appears twice from Entra ID, last seen 25 Nov and 10 Mar, and both rows say "Same device as MAC-00001?". Nothing on screen said which button to press: the row you start from is the one that stays, and the other joins it. Nothing said what keeping the old record costs either: where a device's sources disagree, the worse answer counts.

- **The merge window says which row stays.** In plain words: this row (named as above, with when it was last seen) stays, with its history, and the other joins it. The window's title alone isn't enough. This applies to both the "Same device as …?" pill and Merge with another device….
- **A stale record joining is called out.** When the record joining hasn't been seen by any of its sources for 30 days or more, the window says so before you merge. Its answers (managed, compliant, encrypted and the rest) will still count against this device, the worse one winning. If it's an old registration, removing it at its source (for example, deleting the stale device in Entra ID) drops it out at the next read instead. The person can still merge.

## Done when
- [x] When two choices would still read the same after serial number and source, each label adds what differs, gone or when last seen (e.g. "E2E-LT-09 (from Fake SentinelOne, gone)"). The same naming is used in the window's title and on the pills.
- [x] A screen reader names each choice differently (the accessible name, not only the line beneath).
- [x] The merge window says which device stays and which joins it, from both the pill and Merge with another device….
- [x] A record joining that was last seen 30 or more days ago gets the stale-record warning in the merge window; a recent one doesn't.
- [x] Tests:
  - two same-named, same-source devices without serials, one gone, get different labels;
  - the window names which device stays;
  - the stale warning shows at 30 days and not at 29.
- [x] Staging: the E2E-LT-09 search above shows two different labels, and the merge window shows which stays and the stale warning for the gone one.

Independent (front end only, no API change: last seen and gone are already on each device).

Steve, 11 Dec: log it, don't start the work yet. Later 11 Dec: pick it up (with COM-2531), and add the two points above.