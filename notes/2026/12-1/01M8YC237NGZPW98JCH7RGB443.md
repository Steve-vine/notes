---
id: 01M8YC237NGZPW98JCH7RGB443
created: 2026-12-03T16:33:34.453478Z
updated: 2026-12-03T17:27:13.348032Z
type: task
title: 'Awaiting retest reads as its own state in the User Portal and on the Fix card: the owner''s asset card doesn''t list it under Open vulnerabilities, its fix-by says the clock has stopped, and a confirmed fix names who confirmed it'
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2417
sprint: s5b5ggc
comments:
- id: 01M8YF46TGANRKBNF1PBN4WWWG
  author: Steve Vine
  at: 2026-12-03T17:27:09.392443Z
  text: |-
    Built: PR #2421, merged to main 3 Dec 17:26 (fcb43a762). No migration.

    What you'll see:
    - **Portal, the owner's asset card:** a vulnerability marked fixed but not yet confirmed is no longer under Open vulnerabilities. It has its own **"Awaiting retest (N)"** heading with "Marked fixed, waiting for the fix to be confirmed. Their fix-by clocks have stopped." Each row reads "Fix-by clock stopped". The Open heading now gives its count, "Open vulnerabilities (N)", and disappears when none are open.
    - **Portal, a vulnerability's page:** Fix by reads "Jan 2, 2027 stopped while it awaits a retest", as in Compass. The state line gives the days waited: "Marked fixed on Dec 3, 2026 (3 days). Waiting for someone to check it to confirm it fixed."
    - **Portal, My vulnerabilities:** the Fix by date of one awaiting retest is followed by "stopped".
    - **The Fix card, in Compass and the Portal,** names what confirmed a fix: "Fixed, confirmed by E2E Admin A", "Fixed, confirmed by Version match", "Fixed, confirmed by Nessus", "Fixed, confirmed by retest". In Compass the person's note shows beneath it, and a retest's reason is shown once.
    - Nothing is named where nothing confirmed the fix: fixed before COM-2408, or closed because its server was excluded from a check.

    Calls made:
    - The confirmer is read from the vulnerability's latest "Fixed, confirmed by …" line, only while it's Fixed and not reopened since, so no new stored data was needed.
    - Checked with nothing to change: the Portal home lists only open ones as a Fix (one awaiting retest appears only once flagged, as "Get it retested"); the Portal menu; My vulnerabilities has no counts.

    Tested: integration tests for a person's, Nessus's and a retest's confirmation, reopening, and fixed with no confirmation. Screen tests for the asset card's grouping, the Portal's fix-by wording and the Fix card's confirmed-by line. CI was green.

    To check on staging after the redeploy: my recheck in E2E Test Company.
assignee: steve
label:
- bug
priority: medium
task_status: review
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