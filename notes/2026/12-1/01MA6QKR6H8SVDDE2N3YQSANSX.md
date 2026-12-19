---
id: 01MA6QKR6H8SVDDE2N3YQSANSX
created: 2026-12-19T08:45:04.593227Z
updated: 2026-12-19T08:59:00.859453Z
type: task
title: Every change carries its change-log line (New, Improved or Fixed), checked on each PR, and a release files the waiting lines under its version
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2632
sprint: sjwgmjf
blocked_by:
- 01MA6QKE0J6D697Y75NWQRPGW9
assignee: steve
label:
- feature
priority: medium
task_status: active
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