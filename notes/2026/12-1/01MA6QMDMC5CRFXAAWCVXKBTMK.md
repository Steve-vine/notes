---
id: 01MA6QMDMC5CRFXAAWCVXKBTMK
created: 2026-12-19T08:45:26.540671Z
updated: 2026-12-19T10:58:05.04887Z
type: task
title: 'Change log history: every release from v0.1.0 to the latest gets its lines, written from what it shipped'
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2634
sprint: sjwgmjf
blocked_by:
- 01MA6QKR6H8SVDDE2N3YQSANSX
comments:
- id: 01MA6TBK0HM86NB7WVY5TV1QHG
  author: Steve Vine
  at: 2026-12-19T09:33:02.865798Z
  text: |-
    Done: merged in PR #2625 (e4e8c0405), 19 Dec 09:27.
    - All 54 releases from v0.1.0 to v0.53.0 have their lines: 1,742 in all, each dated from its tag. v0.2.1 has none, as it was only a deployment fix.
    - v0.1.0 is summarised as 34 lines, one per feature that shipped.
    - Left out: CI, the chart and infrastructure, runners, tests, decision-only tasks, dependency bumps, and memory or performance work nobody would see.
    - Checked: every file is valid, and a scan for code words found none.
    - For Steve's skim before the release: v0.17.0 alone has 382 lines (that was a very large release). Any line can be reworded by editing its file under changelog/releases/.
- id: 01MA6Z79KRSZAQPMWM9K8MTS47
  author: Steve Vine
  at: 2026-12-19T10:58:05.048613Z
  text: |-
    Pre-UAT: Passed (staging staging-20261219-1032, 19 Dec ~11:00, as E2E Viewer)
    - Overview ▸ Change log lists 0.53.0 down to 0.1.0 (54 releases) below the staging build, each dated from its tag (0.1.0 is 10 Sep 2026, 0.53.0 is 19 Dec 2026).
    - 1,745 lines in all: the 1,742 history lines plus the build's 3. v0.1.0 has 34 New lines; 0.2.1 reads "No changes people would notice"; 0.17.0 has 382.
    - Spot check: 0.53.0's 17 lines are in on-screen words with no code names (screenshot COM-2633/02).
    - Still to do: Steve's skim before the release.
assignee: steve
label:
- feature
priority: medium
task_status: review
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