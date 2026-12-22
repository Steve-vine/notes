---
id: 01MAEP5S5Z7D08CP4G4YD0HMWE
created: 2026-12-22T10:53:53.727704Z
updated: 2026-12-22T11:13:00.586255Z
type: task
title: 'Software move dry run: an "every version" rule can''t move (internal message), and Windows 11 versions like 24H2 aren''t read as release lines'
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2688
sprint: shmmcvn
assignee: steve
label:
- bug
priority: medium
task_status: active
---
Found in the pre-UAT pass on 22 Dec (staging d8ad002dc), E2E Test Company, while checking COM-2675 (the dry run only, through Polaris; nothing was moved).

**What happens**
The dry run lists 18 problems. Most are expected: hand-entered entries no product in the map matches. Two look wrong:
- **The rule "Every version of Microsoft Edge"** (match) is a problem with the message "A title rule's op is one of is, starts, contains, pattern". It's one of Compass's own whole-product rules, so it should become a title rule on the software map. The message is about internals, so Steve can't act on it. Production has more rules like this, made with "every version".
- **Windows 11 Pro 24H2 / 26H2 and Windows 11 Enterprise 23H2** (SFT-28, SFT-29, SFT-55) can't become release lines of Windows 11 (SFT-27). The message is "its version (24H2) names no release line: 24H2 isn't shaped as shared's rule reads". For Windows, 23H2 / 24H2 / 26H2 are the release lines. The wording ("shared's rule") is also internal.

**Done when**
- An "every version" match rule moves to a title rule on the software map, or the dry run says in plain words why not and what to do.
- Windows feature-update versions (23H2, 24H2, 25H2, 26H2) read as Windows 11 release lines, so those entries become release lines of the Windows 11 catalogue entry.
- Dry-run problems are worded for a person deciding, with no rule internals.