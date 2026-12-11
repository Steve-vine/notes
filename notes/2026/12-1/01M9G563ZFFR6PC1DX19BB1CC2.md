---
id: 01M9G563ZFFR6PC1DX19BB1CC2
created: 2026-12-10T14:19:46.031982Z
updated: 2026-12-11T08:21:58.442405Z
type: task
title: 'Devices: Merge with another device… on a device''s window joins any two rows by hand, with a reason, including a pair someone split or called "not the same"'
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2511
sprint: sajrxtp
comments:
- id: 01M9GGFKM91701P2FXEX5NW331
  author: Steve Vine
  at: 2026-12-10T17:37:11.305149Z
  text: 'Steve, 10 Dec ~17:35 GMT: go with the first suggestion, "Merge with another device…" on a device''s window. The body is rewritten to that scope, and "Take back not the same" is dropped. Ready to build.'
- id: 01M9GJZQJWBDZT04FYHSZR26VH
  author: Steve Vine
  at: 2026-12-10T18:20:56.796574Z
  text: |-
    Merged in PR #2511 (10 Dec). It turned out to need no API change or migration: the existing merge already accepted any two devices of the company.

    **The window.** Merge with another device… sits at the top right of a device's window. You search by any name its sources give it, or by serial number (capitals and spaces ignored). Nothing is listed until you type, and the device itself is never listed. Each result shows its name (same-named rows told apart), with "From … · Serial number … · Last seen …" underneath; a gone row says so. Merge stays disabled until there's a reason. If the window's device is gone and the one picked is live, the live one is kept and the window moves to it.

    **Overriding a split or Not the same.** Activity adds ", which <name> had marked not the same on <date>", and that record is cleared, so a later split works cleanly. A split and a Not the same are stored the same way, so Activity says "marked not the same" for both.

    **Polaris.** Its merge tool description now says it takes any two devices, says what it overrides, and asks first.

    **Device names.** A merged device now takes its name from Entra ID first, then from its own sources before ones that joined by hand.

    The staging check (LT-09's gone record into the E2EX0009 row, then split back) is mine after the deploy.
- id: 01M9GPR21JXXKJB8C15B7KGF87
  author: Steve Vine
  at: 2026-12-10T19:26:39.6663Z
  text: |-
    Staging check passed (31446d289, 10 Dec ~19:21, E2E Test Company, E2E Admin A). The live E2E-LT-09 pair was left alone.

    **Merge.** On the E2EX0009 row's window I clicked Merge with another device… and searched "E2E-LT-09". Two results appeared, each with its sources, "No serial number" and either "Last seen 10 Dec 2026" or "Gone from every source". I picked the gone one. The window then read "Merge E2E-LT-09 (from Fake SentinelOne …) into E2E-LT-09 (serial number E2EX0009): one row from now on…", and Merge stayed disabled until a reason was given. After merging, the SentinelOne source read "By hand" / "No longer there".

    **Activity.** It reads "merged E2E-LT-09 (from Fake SentinelOne (staging test, COM-2502) · Devices) into E2E-LT-09 (serial number E2EX0009), which E2E Admin A had marked not the same on 10 Dec: COM-2511 staging check: SentinelOne's old record of LT-09".

    **Split back.** Split off… put it back as its own gone row, with its own Activity line. Back to three rows; the live pair kept one suggestion each.

    **One small point.** The two results' radio labels are identical; only the line beneath tells them apart, which is fine on screen but not for a screen reader.

    Screenshots: ~/compass-uat/sajrxtp/COM-2511/.
- id: 01M9J33PHAMFQGDSJM9A7V2SMB
  author: Steve Vine
  at: 2026-12-11T08:21:58.442109Z
  text: The identical-labels point from the staging check is logged as COM-2530 (low, sprint 140, To do). Steve said on 11 Dec not to start it yet.
assignee: steve
label:
- feature
priority: low
task_status: review
---
Found in pre-UAT of COM-2498 (10 Dec). Once someone splits a device or says two rows are **Not the same**, Compass never suggests them together again. Nothing on screen joins them afterwards, because Merge is only offered on a suggestion. A slip is permanent unless someone edits the database. That's against the spirit of ADR 0163, where something closed by mistake can be put right with a reason.

**Steve chose (10 Dec 2026): Merge with another device… on a device's window.** The smaller "Take back not the same" option is dropped.

## What people see
- On a device's window (Inventory ▸ Devices), anyone who can merge devices today sees **Merge with another device…**.
- It opens a window where they pick the other row, searching by name or serial number. Each result shows its sources, serial number and last seen, so same-named rows can be told apart. A reason is required.
- On merge it's one row from then on, with every source of both. The sighting that joined shows as **"By hand"** under How it joined. Activity records it like any merge, with the reason, naming each row as COM-2509 does.
- It works for any two rows of the company, whether or not Compass suggested them. That includes a pair someone split or marked "Not the same": the merge overrides that, and Activity says so ("…, which E2E Admin A had marked not the same on 10 Dec").
- A gone row can be merged into a live one (an old record of the same laptop). The device can't be merged with itself, or with a row in another company.
- Split still works on a hand-made merge, as on any other.
- Polaris can do the same: merge any two named devices with a reason, after saying what will happen.

## Done when
- [x] Merge with another device… on the device's window, with search by name or serial, sources shown, and a reason required.
- [x] Works on any pair in the company, including one split or called not the same; Activity says when it overrides that.
- [x] The joined sighting reads "By hand"; Split undoes it.
- [x] Only people who can merge today see it; Inventory viewers don't.
- [x] Polaris's merge tool takes any two devices, not only a suggested pair.
- [x] Tests: a hand merge, a hand merge after a split, one after Not the same, refusal across companies and with itself.
- [x] Staging check without touching the live E2E-LT-09 pair Steve keeps for UAT: merge LT-09's gone old SentinelOne record into the LT-09 serial-number row (E2EX0009) by hand, see "By hand" and the Activity line, then split it back off.

On the chain (API change). Not started until now: Steve said yes on 10 Dec.