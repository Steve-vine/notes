---
id: 01M8Y1SM4YZ4K12VZF7VPC920P
created: 2026-12-03T13:34:11.102599Z
updated: 2026-12-03T16:33:50.17341Z
type: task
title: 'A new vulnerability state, Awaiting retest: marked fixed but not yet confirmed by its source, a retest or a person; its fix-by clock stops, and Settings can flag or reopen it after a number of days'
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2408
sprint: s5b5ggc
comments:
- id: 01M8Y5P6XKYZ6417GNPSMEF8CC
  author: Steve Vine
  at: 2026-12-03T14:42:13.554958Z
  text: |-
    Built: PR #2416, merged to main 3 Dec. Migration 1007 adds the Awaiting retest state and moves existing "Fixed, waiting for the source to confirm" vulnerabilities into it, the wait starting at their marked-fixed date.

    What you'll see:
    - **A sixth state, Awaiting retest**, with its own dot and colour, in the register's state filter. **Mark fixed** always leads to it, never straight to Fixed; bulk Mark fixed and the Portal too.
    - **Ways out:**
      - **A scanner, cloud, feed, the server agent or Version match:** its next look that no longer sees it gives "Fixed, confirmed by <source>". A look made after the mark that still sees it sends it back to Open, with the history "Still seen by <source> after it was marked fixed". An earlier read never reopens it.
      - **A pen-test retest:** Resolved gives "Fixed, confirmed by retest"; Still open sends it back to Open.
      - **Recorded by hand:** a **Confirm fixed** button for Work vulnerabilities holders. It asks "How you checked it is fixed" and suggests adding the check to Files. The result is "Fixed, confirmed by <name>".
      - **Reopen** with a reason, as from any state.
    - **The vulnerability page** says "Awaiting retest: waiting for <X> to confirm it fixed, since <date> (N days)". Fix by reads "stopped while it awaits a retest": never overdue, and the original date is kept if it goes back to Open. The Mark fixed window says what it will wait for.
    - **Vulnerabilities ▸ Settings:**
      - "Flag one awaiting retest after [30] days" is on by default. It shows "Awaiting retest for 30+ days" on register rows and the Overview, and gives the owner a "Get it retested" action, also in the digest mail.
      - "Reopen one awaiting retest after [N] days" is off by default. When it fires, the vulnerability reopens as Compass's with the history "No retest within N days". 0 turns either off.
    - **Figures:** the Overview has an Awaiting retest card, showing "N for 30+ days" in orange when any are flagged, linking to them. They're never counted as open, fixed or overdue. Days to fix run from first seen to the confirmed fix.
    - **The asset's Security card** shows "N awaiting retest". In the **User Portal**, an owner marks fixed as now and sees what it waits for, but can't confirm it.
    - **Polaris** knows the state (since when, days, flagged) and has Confirm fixed, needing Work vulnerabilities.
    - Workflows label it Awaiting retest and never treat it as overdue. Cloud evidence checks mention ones awaiting retest without failing on them.
    - ADR 0129 §4 and §4a have dated Amended blocks, and ADR 0188 has one beside COM-2405's.

    Calls made:
    - Confirm fixed is offered only where a hand record is the only source. A pen-test finding waits for its retest; a person can still reopen it.
    - **Interaction with COM-2405:** if Compass stops judging a package (a fallback kernel, a leftover or removed package) while one is Awaiting retest, it closes as Compass's False positive "Closed: …", as an open one would. Nothing is left to retest. One never marked fixed, or Accepted, that a source stops seeing still becomes Fixed, confirmed by <source>.
    - Going back to Open because still seen doesn't add to the "reopened" figure, since it was never confirmed fixed.
    - Reopen-after runs in the nightly task that already reopens expired acceptances.
    - The register flag uses the setting's N ("30+ days"). The page and the Portal show the actual days waited.

    Tested: new backend tests cover each way out, an old look not reopening it, the register filter, not overdue, the Overview counts, the asset count, flag/action/mail, flag off, and reopen-after. A migration test covers moving existing "waiting for the source" ones, and down and up again. Screen tests cover the vulnerability page, Overview, register and settings. The unit suite passed with 5334, plus 71 related integration files. CI was green.

    To check on staging (my pre-UAT, in E2E Test Company): Confirm fixed on a hand-recorded one, the Settings switches, the Overview card and flag, the asset badge and the Portal; the migration on staging's data. A real scanner or agent look confirming or reopening one needs a real connection; tests cover it with stubbed sightings.
- id: 01M8YC2JJXAV40RW18HT1XKCSV
  author: Steve Vine
  at: 2026-12-03T16:33:50.173148Z
  text: |-
    Pre-UAT on staging (7aa8d8413, E2E Test Company): **Failed** on one point (the Portal), fixed forward as **COM-2417**. Everything else passed. Real reads confirming and reopening were checked on the Ubuntu test server.

    **Screens** (E2E Admin A, vulnerabilities recorded by hand):
    1. **VUL-135, Mark fixed.** The window says "It awaits a retest until someone with Work vulnerabilities confirms it fixed. Its fix-by date stops counting meanwhile." Then:
       - State "Awaiting retest", with Fix by "3 Mar 2027 — stopped while it awaits a retest".
       - "Awaiting retest: waiting for someone to check it to confirm it fixed, since 3 Dec 2026 (0 days)".
       - Buttons Confirm fixed and Reopen.
    2. **VUL-135, Confirm fixed** with a note: State Fixed. Timeline "Fixed, confirmed by E2E Admin A: Pre-UAT of COM-2408: re-ran the check by hand, clean."
    3. **VUL-136, Mark fixed, then Reopen** with a reason: back to Open, with its original fix-by date ("3 Mar 2027 — 90 days left").
    4. **Vulnerabilities ▸ Settings:** "Flag one awaiting retest after [30] days" is on, and "Reopen one awaiting retest after [60] days" is off, each with its explanation.
    5. **Overview:** an "AWAITING RETEST 1 — Marked fixed, not yet confirmed" card, separate from Open 122 and Overdue 2.
    6. **The register's State filter:** "Open (122) / Awaiting retest (1) / Fixed (6) / Accepted (4) / False positive (1)".
    7. **srv-rig-ubuntu's Security card:** "37 open" with a "1 AWAITING RETEST" badge.
    8. **Portal, as E2E Asset Owner:** after Mark fixed, State "Awaiting retest", with "Marked fixed on Dec 3, 2026. Waiting for someone to check it to confirm it fixed." Only Comment is left, with no Confirm fixed or Reopen.

    **A source confirming** (Version match on srv-rig-ubuntu, through Polaris on staging):
    1. 16:04: Mark fixed on VUL-37 (libxml2, held back). It shows Awaiting retest, waiting for Version match; fix-by stays 27 May 2027 and it isn't overdue.
    2. Read now without fixing: back to Open, "Still seen by Version match after it was marked fixed."
    3. Mark fixed again, install the fix, Read now: "Fixed, confirmed by Version match: it no longer sees it." The Overview's Awaiting retest count went from 1 to 0.
    4. Held back again and Read now: VUL-37 reopened, "Seen again by Version match". The test server ends as it started.

    **Failed: the Portal** (COM-2417):
    - The owner's Portal asset card lists the Awaiting retest VUL-134 under "Open vulnerabilities", with no state. That breaks "neither open nor fixed"; Compass's own header for that system read "None open".
    - The Portal's Fix by shows the date plainly, without "stopped while it awaits a retest", and doesn't give the days waited.

    Also folded into COM-2417: after Confirm fixed, the Fix card's State reads just "Fixed". "Fixed, confirmed by <name>" is only in the timeline, while an acceptance shows "Accepted by …" on the card.

    Couldn't check: the flag and reopen-after at their day counts, since they need 30 or more days to pass. The tests cover both.

    Clean-up: VUL-135 and 136 Logged in error. VUL-37 is Open again (held back), as at the start.

    Files: ~/compass-uat/sprint-136/COM-2408/ (vul-135-awaiting-retest, vul-135-fixed-confirmed, vul-136-reopened, settings-retest, overview-awaiting-retest-card, register-state-awaiting-retest, asset-security-card-awaiting-retest, portal-owner-awaiting-retest .png; 01-mark-fixed-then-still-seen.txt, 02-held-package-up-fixed.txt, 03-held-package-down-reopened.txt).
assignee: steve
label:
- improvement
priority: medium
task_status: review
---
**On the chain** (a new state, so a migration). Amends ADR 0129 §4 and §4a. Decided by Steve on 3 Dec while testing sprint 136.

## What happens now
- There are five states: Open, Fixed, Accepted, False positive, Logged in error.
- A person who marks a scanner's or feed's vulnerability fixed early gets **"Fixed, waiting for the source to confirm"**: Fixed, with a note. It turns "Fixed, confirmed by <source>" when the source agrees.
- A pen-test finding becomes "Fixed, confirmed by retest" only when the retest is imported.
- A hand-recorded one marked fixed is simply Fixed, confirmed by nobody.
- The Vulnerability Management Policy says: *"Fixed means verified. A weakness is closed only when a rescan or retest shows it has gone. Penetration test findings are retested before they are closed."* Today "fixed, waiting" counts as Fixed in the figures.

## What Steve decided
- **A sixth state, Awaiting retest**, between Open and Fixed. **Mark fixed** puts a vulnerability into **Awaiting retest**, never straight into Fixed (with the note on what was done, as today).
- **Leaving it:**
  - **From a scanner, cloud, feed, server agent or Version match:** the source's next look that no longer sees it moves it to **Fixed, confirmed by <source>**. If the source still sees it, it goes **back to Open**, with history saying "Still seen by <source> after it was marked fixed".
  - **Pen test:** the retest import's "Resolved" moves it to **Fixed, confirmed by retest**; "Still open" sends it back to Open.
  - **Recorded by hand:** a person with Work vulnerabilities presses **Confirm fixed**, with a note or evidence of the check: **"Fixed, confirmed by <name>"**.
  - A person may also **reopen** it with a reason, as from any state.
- **Fix-by clock stops** while it's Awaiting retest: it can't become overdue. Back to Open, it keeps its original fix-by date, so it may be overdue at once.
- **Settings (Vulnerabilities ▸ Settings), new:**
  - **Flag after N days:** one still awaiting retest after N days shows "Awaiting retest for N+ days" on the register and the Overview, and its owner is reminded (through the actions queue and mail, as other reminders are).
  - **Reopen after N days:** one still awaiting retest after N days goes back to Open automatically, as Compass's, with history saying "No retest within N days".
  - Each can be off. Assumed defaults: **flag after 30 days on, reopen off.**
- Existing **"Fixed, waiting for the source to confirm"** vulnerabilities move to **Awaiting retest** when this ships, with their marked-fixed date as the start of the wait.

## What people see
- **Awaiting retest** as a state everywhere states appear: the register's state filter and dot, the vulnerability page, the asset's Security tab, the User Portal, Polaris.
- **Figures:** it counts as **neither open nor fixed**. Its own count is on the Overview, with the stale ones flagged. It isn't overdue. The average days to fix counts from first seen to **confirmed** fixed.
- An owner in the User Portal can mark fixed (→ Awaiting retest) as now. Confirm fixed is for Work vulnerabilities holders.
- Accepted, False positive and Logged in error are unchanged. An Accepted one the source stops seeing still becomes Fixed.

## Also
- Append dated **Amended** blocks to ADR 0129 §4 (states) and §4a (closing). Check every other ADR and screen that names the states.
- Interacts with COM-2405 (Version match closing with a reason) and COM-2407 (owners accepting their own). Keep them consistent.

## Done when
- On staging: marking a scanner's vulnerability fixed shows Awaiting retest, and the next read that doesn't see it confirms it Fixed. One still seen goes back to Open. A pen-test finding waits for its retest. A hand-recorded one is confirmed by a person.
- The settings flag and reopen at their day counts. The Overview counts Awaiting retest separately and not as overdue.
- A test covers each way out, the clock stopping, both settings, and the move of existing "waiting for the source" ones.