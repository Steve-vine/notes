---
id: 01MA6QMDMC5CRFXAAWCVXKBTMK
created: 2026-12-19T08:45:26.540671Z
updated: 2026-12-19T08:59:06.918747Z
type: task
title: 'Change log history: every release from v0.1.0 to the latest gets its lines, written from what it shipped'
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2634
sprint: sjwgmjf
blocked_by:
- 01MA6QKR6H8SVDDE2N3YQSANSX
assignee: steve
label:
- feature
priority: medium
task_status: active
---
Sprint 143 (Change log). Uses the line format from COM-2632. Steve asked for history from v0.1.0 (19 Dec 2026).

## Why
On the first day the Change log should hold every release, not start empty.

## What people see
- Every release from **v0.1.0** to the one before the change log shipped is listed, with the date it was made (from its tag).
- Each release opens to one line per change people would notice: New, Improved or Fixed, written in the words on the screen. Internal work (CI, releases, memory, performance with no visible effect, chart and infrastructure) is left out.
- **v0.1.0** (everything up to 10 Sept 2026, about 650 changes) is summarised as one line per feature that shipped (Frameworks, Risk register, Content, Vendor Management, Access Control…), not one per change.

## Done when
- [ ] All 54 releases v0.1.0 to v0.53.0, plus any cut before this lands, have their lines and dates.
- [ ] No internal-only change has a line, and every line uses on-screen words (no class, table or endpoint names).
- [ ] Steve has skimmed it before it is released (his pre-release review covers this too).

## Notes
- **Independent** (data only). It needs COM-2632's format.
- Source: each release's merged changes (git log vPREV..vX). The PR titles are already behaviour sentences, so shorten and classify rather than invent. Roughly 2,440 changes up to v0.53.0.
- Large but mechanical. Split it by range of releases if it helps review.