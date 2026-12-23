---
id: 01MAHCTEKWPVA9S1GMTTG8D9VD
created: 2026-12-23T12:08:08.572031Z
updated: 2026-12-23T13:05:33.285764Z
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