---
id: 01M8YC237NGZPW98JCH7RGB443
created: 2026-12-03T16:33:34.453478Z
updated: 2026-12-03T16:33:37.833445Z
type: task
title: 'Awaiting retest reads as its own state in the User Portal and on the Fix card: the owner''s asset card doesn''t list it under Open vulnerabilities, its fix-by says the clock has stopped, and a confirmed fix names who confirmed it'
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2417
sprint: s5b5ggc
assignee: steve
label:
- bug
priority: medium
task_status: active
---
**Fix-forward for COM-2408** (merged, PR #2416). Independent (screens and the portal's answers, no migration). Found in Claude's pre-UAT on staging, 3 Dec (7aa8d8413, E2E Test Company).

## What happens now
- **User Portal, the owner's asset card:** VUL-134, which is Awaiting retest, is listed under **"Open vulnerabilities"**, with no state shown. Meanwhile the internal asset header for the same system reads "VULNERABILITIES None open". COM-2408 says Awaiting retest counts as **neither open nor fixed**.
- **User Portal, the vulnerability page:** it says "Marked fixed on Dec 3, 2026. Waiting for someone to check it to confirm it fixed.", but its **Fix by** shows "Jan 2, 2027" plainly. In Compass the same field reads "… stopped while it awaits a retest", and the page gives the days waited.
- **Compass, the Fix card after Confirm fixed:** State reads just "Fixed" plus the note. "Fixed, confirmed by E2E Admin A" appears only in the timeline. An accepted one, by contrast, shows "Accepted by …" on the card (COM-2407).

## Wanted
- The Portal's asset card doesn't count or list an Awaiting retest vulnerability as open. It shows it separately (e.g. "Awaiting retest (1)"), or with its state beside it, consistent with the Compass asset's "N awaiting retest" badge.
- The Portal's Fix by reads as in Compass: "… stopped while it awaits a retest". The Portal also shows the days waited, as the vulnerability page does.
- The Fix card's State says who or what confirmed a fix: "Fixed, confirmed by <name>", "… by Version match", "… by retest".
- Check every other Portal list that shows "open" vulnerabilities (My vulnerabilities' counts, the portal home) for the same.

## Done when
- On staging, a hand-recorded vulnerability on E2E Asset Owner's system marked fixed shows on the owner's Portal asset card as Awaiting retest, not under Open, with the fix-by clock shown as stopped.
- After Confirm fixed, the Fix card reads "Fixed, confirmed by <name>".
- Tests cover the Portal asset card's grouping, the Portal's fix-by wording and the Fix card's confirmed-by line.