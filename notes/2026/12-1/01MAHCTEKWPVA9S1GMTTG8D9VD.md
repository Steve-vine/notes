---
id: 01MAHCTEKWPVA9S1GMTTG8D9VD
created: 2026-12-23T12:08:08.572031Z
updated: 2026-12-23T14:05:27.578074Z
type: task
title: Security Feed reads "prior to 159.0.8154.112" as "159.0.8154.112 to before 159.0.8154.112", so no version falls in it and real findings are missed (201 Chrome advisories, 9–18 Dec; some Tanium)
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2702
sprint: shmmcvn
comments:
- id: 01MAHG3FKJXW76TWJ65PHKXAYA
  author: Steve Vine
  at: 2026-12-23T13:05:30.226295Z
  text: |-
    Built and merged: PR #2689 (main 1578b27aa). Not deployed.

    The cause
    When a vendor's own CVE record says "prior to 159.0.8154.112", the record has to name a first version too, and the vendor puts the fix there as well. Until NVD has done its own analysis, the Security Feed reads the vendor's record, and it stored that literally as "159.0.8154.112 to before 159.0.8154.112", a range nothing falls in. So every Chrome was judged not affected by those advisories. Once NVD analyses a CVE it replaces the range with a correct "before 159.0.8154.112", which is why the count shrinks over time.

    What changed
    - "Prior to X", "before X", "earlier than X" and "< X" now read as any version before X, with no lower bound unless the source gives one. This applies to every source, whoever wrote it, and isn't specific to Chrome.
    - A range that starts after it ends (for example "160.0 to before 150.0") is never used to judge. It reads Can't compare with its reason ("the range starts at 160.0, after its end"). On a machine it makes the advisory Possible rather than not affected. It also appears in the software map's maintenance queue under the source "advisory", naming the advisory.
    - Advisories already stored are put right on deploy with no manual step. The deploy's usual "tidy the Security Feed's product names" step now tidies every stored range too, then matches watch lists again. Anything read after the deploy is stored correctly as it arrives.
    - New benchmark cases: Chrome just behind a "prior to" fix is Confirmed, Chrome past it is not affected, and a range that starts after its end is never not affected.

    The numbers on staging (read only, estimated from a sample, not counted one by one)
    - The ~201 figure has shrunk, because NVD has since analysed many of these CVEs. About 90 Chrome advisories still have the empty range: about 70 fixed in 159.0.8154.107 (16 Dec), about 16 in 159.0.8154.112 (17 Dec), and 2 older ones (18 Dec). Examples: CVE-2026-153106, CVE-2026-155246, CVE-2026-155412, CVE-2026-155413.
    - Test Company's Chrome: about 580 machines are on 159.0.8154.113 and gain nothing. About 176 are on .107, .108 or .110, just behind .112. About 190 are older still (.58 to .60, 158, 156 and 151).
    - Expected change: about 19,000 more Confirmed in Test Company's "Raise inferred findings" preview (somewhere between 10,000 and 27,000, depending on how many of the 16 Dec advisories are still awaiting NVD). The preview needs working out again after deploy. As expected, the gain falls on Chrome machines just behind the latest build.
    - Tanium: Test Company has Tanium Client 7.6.4.2033 on 34 devices. The recent Tanium advisories I saw name other Tanium products (Engage, TanOS, Server and so on), not the Client. I didn't check all 261 one by one, so whether any Tanium advisory hits these 34 devices is unconfirmed. Any that has this shape is fixed the same way.

    Data steps for Steve: none.
- id: 01MAHKH8MT8HR8WJTJYS8XN4X0
  author: Steve Vine
  at: 2026-12-23T14:05:27.577849Z
  text: |-
    Pre-UAT check (staging 1578b27aa, 23 Dec ~14:05): PASSED

    1. How the advisories read now (Security Feed, read only)
    - CVE-2026-153106: Chrome affected "before 159.0.8154.107", fixed in .107 (this one is Chrome on Android)
    - CVE-2026-155246: "before 159.0.8154.112", fixed in .112. The item page's Affected versions table shows the same.
    - CVE-2026-155412: "before 154.0.8037.57"
    - CVE-2026-155413: "before 156.0.8078.47"
    None reads "X to before X" any more. The last two are the older-line ones from 18 Dec, so they name 154/156, not 159.0.8154.1xx.
    "Which servers are exposed" only covers servers, so it lists nothing for these Chrome CVEs. The machine-level effect shows in the preview below instead.

    2. Test Company: Vulnerabilities ▸ Settings ▸ "Raise vulnerabilities inferred from installed software" switched on, NOT saved
    - The preview worked itself out on switching (13:59). "Work it out again" (14:03) gave the same figures.
    - Now: 770,956 Confirmed, 1,161 Known exploited, 1,124,380 Possible, across 1,209 machines. 470 Confirmed have no fix yet. 0 Out of support, no fix.
    - Chrome: 459 machines (at 159.0.8154.108, .59, 158.0.8127.108), 450,316 Confirmed and 492 Known exploited
    - Edge: 1,179 machines, 278,091 Confirmed, 389 Known exploited, 101,404 Possible
    - Before the fix: 758,723 total, Chrome 392,273, Edge 323,901
    - Total Confirmed went up 12,233, which is inside the expected 10,000–27,000.
    - The Chrome line itself went up 58,043 and Edge went down 45,810. Those two together are exactly +12,233, the whole rise. So no other product changed. Most of Chrome's rise is findings moving from Edge to Chrome on the same machines: the top advisories are named against both "Google · Chrome, Microsoft · Edge", and there's one finding per CVE per machine. Now that Chrome falls in the range, Chrome is credited with them. The real new exposure is the +12,233. (That's my reading of the figures; I didn't check machine by machine.)
    - I switched it back off and left without saving. After a reload it reads off and Save is disabled.

    3. Maintenance queue (Test Company)
    The Can't compare section holds only Visual Studio Code from Intune (four-part installer numbers, 37 machines). Nothing appears under the source "advisory", so no impossible ranges are left. 1,465 of 1,532 titles are still unmapped, as before. E2E Test Company has nothing under Can't compare.

    4. E2E Test Company preview (unsaved, worked out 14:04)
    141,607 Confirmed (was 136,180, so +5,427), 459 Known exploited, 21,705 Possible, across 33 machines. Chrome: 27 machines at 131.0.6778.140, 134,622 Confirmed. Edge: 1 machine at 158.0.4370.45, 554 Confirmed. Switched back off. After a reload it reads off, on E2E Test Company.

    Nothing was saved. No new defects. The account is back on E2E Test Company and the browser is closed.
    Screenshots: ~/compass-uat/sprint-144/COM-2702/ (01–02 Test Company preview, 03 setting off after reload, 04 E2E preview, 05 CVE-2026-155246's affected range)
assignee: steve
label:
- bug
priority: high
task_status: review
---
Found by COM-2700's builder on 23 Dec, reading staging's Security Feed (read only).

**What happens**
- For 201 Chrome advisories published 9–18 Dec, the affected range written "prior to 159.0.8154.112" is stored as **from 159.0.8154.112 to before 159.0.8154.112**. That's an empty range, so no version is ever in it.
- So Chrome 159.0.8154.108, for example, is judged not affected by them. These are **missed findings**, the opposite of COM-2700's false ones: real exposure Compass doesn't show.
- A few Tanium products' advisories have the same shape.

**Done when**
- "Prior to X", "before X" and "< X" read as "any version before X", with no lower bound unless the source gives one, for every source that writes ranges that way.
- An empty or impossible range (lower ≥ upper) is never stored as a judgement. It reads **Can't compare**, with its reason, so it shows in the maintenance queue rather than silently judging every version not affected.
- The affected advisories already stored are read again, or corrected, without a manual step.
- A benchmark case (ADR 0203 §10) for "prior to X".
- Report how many advisories and findings change on Test Company: expect more Confirmed on Chrome machines just behind the latest build.