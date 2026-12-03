---
id: 01M8Y1SM4YZ4K12VZF7VPC920P
created: 2026-12-03T13:34:11.102599Z
updated: 2026-12-03T14:42:14.216309Z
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