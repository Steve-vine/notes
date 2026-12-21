---
id: 01MACFAQYNBA0TB2Y1JSV75RXQ
created: 2026-12-21T14:15:47.413893Z
updated: 2026-12-21T15:59:38.957882Z
type: task
title: '[1.1] A source that hasn''t seen a device for weeks makes its answers stale, never "up to date"'
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2658
sprint: shmmcvn
comments:
- id: 01MACJWFQJXSEKT8VPNSKGKJYQ
  author: Steve Vine
  at: 2026-12-21T15:17:54.546821Z
  text: Track 1 (asset register) — quick win. Built by the Track 1 builder started 21 Dec.
assignee: steve
label:
- bug
priority: high
task_status: active
---
**Route stage 1: quick win on today's model.** Independent of the chain, and needs no ADR.

**What's wrong**
On production, MP-26215 reads **"up to date: no critical, high, medium or low missing"**, but Automox last saw it **103 days ago** (9 Sep 2026). Silence reads as safety. The same applies to anything a broken feed fills: Intune has been broken since 20 Dec (COM-2655).

**Done when**
- Each device answer (missing patches, managed, compliant, encrypted, protected) from a source that hasn't seen the device within a set number of days (an Inventory ▸ Settings value, default 14) reads **Stale** with the last-seen date, not as a verdict. The device's patch status reads "Not known: last report N days ago".
- Answers from a feed that is Broken read Stale on every device it fills, naming the feed.
- The fleet checks and figures count stale answers as Not known, not as passed.
- Polaris's device tools say Stale too.