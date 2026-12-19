---
id: 01MA6QKR6H8SVDDE2N3YQSANSX
created: 2026-12-19T08:45:04.593227Z
updated: 2026-12-19T10:58:01.737154Z
type: task
title: Every change carries its change-log line (New, Improved or Fixed), checked on each PR, and a release files the waiting lines under its version
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2632
sprint: sjwgmjf
blocked_by:
- 01MA6QKE0J6D697Y75NWQRPGW9
comments:
- id: 01MA6T1E7Y6QYWN7VAYSTM3185
  author: Steve Vine
  at: 2026-12-19T09:27:30.301831Z
  text: |-
    Done: merged in PR #2624 (88c04b6ad), 19 Dec 09:17.
    - From now on, every PR has to add a change-log line, or say there's nothing to log. If it does neither, the required "changes" check fails and says what to add.
    - Each line is its own file, so two PRs never clash.
    - A release doesn't move any files. When the image is built, it works out which release first carried each line. The release stamps its own date, so a release can still tell which waiting lines are its own.
    - How to write a line is in brief/ways-of-working.md, changelog/README.md and CLAUDE.md. The release steps (scripts/infra/RELEASE.md) say Steve reviews the waiting lines before a tag.
    - There is no separate PR template; the check's message points to the README.
- id: 01MA6Z76C9QWEBJC9RXVE03FTB
  author: Steve Vine
  at: 2026-12-19T10:58:01.73691Z
  text: |-
    Pre-UAT: Passed (staging staging-20261219-1032, 19 Dec ~11:00)
    - The four PRs after this one (#2625–#2628) each added their line and passed the required "changes" check. Two of them ran in parallel, adding lines without clashing.
    - The staging image's build sorted the lines correctly. The three lines merged since v0.53.0 (COM-2633, 2635, 2636) are listed as this staging build. The three "nothing to log" files (2631, 2632, 2634) show nowhere. Every older line sits under its own release.
    - Couldn't check: the release stamping its own date and claiming its lines only happens on a real release tag. Steve: on the next release, its top entry in the Change log should read that version and the day it was cut, with these three lines under it. You'll review those lines before the tag.
assignee: steve
label:
- feature
priority: medium
task_status: review
---
Sprint 143 (Change log). Follows ADR 0201 (COM-2631).

## Why
The Change log and the What's new window need one plain-English line per change people would notice. Claude writes it with the change, Steve reviews a release's lines before it is cut, and the release files them under its version.

## What people see
- Nothing on screen yet. This is how the lines get made.
- Each PR adds its line: **New**, **Improved** or **Fixed**, plus one sentence in the words on the screen. Or it says there's nothing to log (CI, internals, performance with no visible effect).
- A PR with neither fails its checks with a message saying what to add.
- Steve can see and reword every line waiting for the next release before he asks for it. When he asks for a release, Claude first lists those lines for his review.
- Once a release is cut, its lines are filed under that version and the day it was made, and the next release starts empty.

## Done when
- [ ] A PR without a line or a "nothing to log" fails CI with a clear message; one with either passes.
- [ ] Two PRs that each add a line never conflict with each other.
- [ ] After a release, its lines are filed under its version and date and nothing is left waiting.
- [ ] The release's own build can tell which waiting lines are its own (per ADR 0201).
- [ ] brief/ways-of-working.md and the PR template describe writing the line.

## Notes
- **Independent** (no migration, no API change), but the page (COM-2633) reads the format this sets.
- No line, no change log: write one for every change, then let Steve's review trim them.