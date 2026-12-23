---
id: 01MAHCTEKWPVA9S1GMTTG8D9VD
created: 2026-12-23T12:08:08.572031Z
updated: 2026-12-23T12:16:53.482312Z
type: task
title: Security Feed reads "prior to 159.0.8154.112" as "159.0.8154.112 to before 159.0.8154.112", so no version falls in it and real findings are missed (201 Chrome advisories, 9–18 Dec; some Tanium)
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2702
sprint: shmmcvn
assignee: steve
label:
- bug
priority: high
task_status: active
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