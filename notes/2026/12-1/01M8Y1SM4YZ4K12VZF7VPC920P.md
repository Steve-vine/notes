---
id: 01M8Y1SM4YZ4K12VZF7VPC920P
created: 2026-12-03T13:34:11.102599Z
updated: 2026-12-03T13:34:14.853667Z
type: task
title: 'A new vulnerability state, Awaiting retest: marked fixed but not yet confirmed by its source, a retest or a person; its fix-by clock stops, and Settings can flag or reopen it after a number of days'
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2408
sprint: s5b5ggc
assignee: steve
label:
- improvement
priority: medium
task_status: backlog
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