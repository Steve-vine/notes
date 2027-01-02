---
id: 01MBAX5N90W4ZDV40ZHRKJHFA8
created: 2027-01-02T09:54:53.856959Z
updated: 2027-01-02T13:42:10.073819Z
type: task
title: 'Matching rules: two saved at the same moment get the same place in the order'
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2850
sprint: svc4rgm
comments:
- id: 01MBB4D4YBTM61VFTGPH803YB3
  author: Steve Vine
  at: 2027-01-02T12:01:19.3071Z
  text: |-
    Merged: PR #2822.

    **What changed**
    - Matching rules, or asset rules, saved at the same moment each get their own place in the order. Saves and reorders for one company now queue behind each other.
    - Rules already sharing a place are renumbered when the release is installed, in the order they are tried today. Production's two rules at number 8 are put right this way. Companies with no shared place are untouched.

    **Checked:** four rules saved at once take 1 to 4; without the fix all four took 1. Reordering still works. The renumbering is tested both with and without rules that share a place. Full CI run on the PR.
- id: 01MBB5SFFFDPZSMN9J8458KCWJ
  author: Steve Vine
  at: 2027-01-02T12:25:31.887021Z
  text: |-
    Pre-UAT on staging (cbef9d0a4), E2E Test Company: **Passed**

    - Four matching rules saved at the same moment took places 1, 2, 3 and 4.
    - Moving one up on Vulnerabilities ▸ Settings worked, and the order held after reloading. I then removed all four.
    - The renumbering ran with the deploy. Staging had no rules sharing a place, so nothing changed there.

    **For Steve:** after the release, production's two rules at number 8 should be numbered one after the other.

    Screenshot: ~/compass-uat/svc4rgm/COM-2850/
- id: 01MBBA5SWS2T20TVXE7KTZFZCV
  author: Steve Vine
  at: 2027-01-02T13:42:10.073588Z
  text: 'Production on v0.75.0, 2 Jan: **Passed.** The 11 matching rules are numbered 1 to 11 and the 7 asset rules 1 to 7, with none sharing a place.'
assignee: steve
label:
- bug
priority: low
task_status: review
---
**Found on production, 2 Jan 2027 (v0.74.0).** Two matching rules were saved at the same time (through Polaris). Both were saved as number 8 on Vulnerabilities ▸ Settings. Rules are tried in order and the first match wins, so no two should share a number.

No harm in this case: the two rules can't match the same targets, and ties are broken by which was created first.

**Should be:** every rule has its own place in the order, however many are saved at once. Existing ties are put right.

**Done when**
- Two rules saved at the same moment get consecutive numbers.
- Rules already sharing a number are renumbered, keeping the order they are tried in today (number, then oldest first).
- Reordering on screen still works.

**Technical**
- `api/v1/vulnerability_targets.py` ~1095: a new rule takes `max(position)` + 1 for the company without a lock. The first save also places its targets in the same request (366 here, long enough for the caller to time out), so the second reads the old maximum.
- `core/vulnerabilities/asset_rules.py` `next_position` (329) works the same way: fix both. Lock per company before reading the maximum.
- Test with two real concurrent sessions.
- Related, not part of this task: saving a rule that places hundreds of targets can outlast the assistant's time limit although it completes.