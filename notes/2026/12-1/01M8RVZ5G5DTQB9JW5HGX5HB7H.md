---
id: 01M8RVZ5G5DTQB9JW5HGX5HB7H
created: 2026-12-01T13:16:09.093048Z
updated: 2026-12-02T01:48:27.926102Z
type: task
title: 'Software that is no longer installed anywhere drops out of view: the Software list opens on Deployed, and the Security Feed matches only software that is deployed'
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2338
sprint: s5b5ggc
comments:
- id: 01M8SAJ1YRNJP9HVDFAD8EXS39
  author: Steve Vine
  at: 2026-12-01T17:31:08.120709Z
  text: |-
    Built and merged: PR #2351 (72c62c26d on main). No migration or API change: Compass already lets go of an open match nobody has decided on once it stops matching, so withdrawal uses that.

    What people now see:
    - **Inventory ▸ Software opens on Deployed.** The Deployment filter offers All, Deployed and Not deployed. A line under the list reads "n not deployed hidden · Show", and Show switches to All. The choice stays in the address.
    - **Software that isn't deployed is kept**, with its page, history and licences. Its *Deployed on* card says "Not installed on any technology asset, so it isn't checked for vulnerabilities" ("…on any live technology asset…" if it's only on decommissioned ones). Installing it again makes it Deployed with nothing to restore.
    - **The Security Feed's *Everything we run* matches only software installed on at least one live asset.** Decommissioned assets don't count, and a match names live systems only. The same goes for the systems a *Product + versions* rule names.
    - **An open *possibly affects us* match** on software that's no longer deployed is withdrawn and leaves the to-dos. The item's page explains under *Why it doesn't match what we run*: "No longer installed: PHP · 8.2.20 (SFT-n) isn't installed on any live technology asset". It comes back if the software is reinstalled. Confirmed and not-relevant matches stay.
    - **Vulnerabilities already raised** are left alone. Compass adds a note "No longer installed on this system." (and "Installed on this system again." if it returns).
    - **Any change to where software is installed** (an installation added or removed, a resource attached, detached or gone, an asset decommissioned, reopened or deleted) triggers the company's re-match within about five minutes.
    - **Review reminders pause** while software isn't deployed: no next review date and no action, and the page says "Paused while not deployed". They resume once it's installed.
    - **Polaris** lists Deployed by default and says how many it left out. Its Security Feed answers include "No longer installed".
    - The Inventory tile "software out of support" now counts deployed software only, matching the list it opens.

    Trade-offs (no migration):
    - A withdrawn match's own history isn't kept; it's matched afresh if it returns.
    - The "no longer installed" mark on a raised vulnerability is a Compass note, not a label.
    - ADR 0139 §7 has an Amended block.
- id: 01M8T70PCPXY7WH7W5Z3AMDKEP
  author: Steve Vine
  at: 2026-12-02T01:48:27.925931Z
  text: |-
    Pre-UAT: **Passed** (staging 958a8994e, E2E Admin A, E2E Test Company, 2 Dec ~01:20–01:33 UTC)

    1. Inventory ▸ Software opens on Deployment: Deployed, showing 16 of 18, with "2 not deployed hidden · Show" under the list. Show switched the filter to All, and the address became ?deployment=. All 18 were listed, Windows 11 Pro (SFT-27) and Windows 11 Pro 24H2 (SFT-28) reading Not deployed.
    2. Removing the last installation: I removed PHP 8.2.20 (SFT-15) from AST-32 E2E pre-UAT 102 web-1, its only installation. Its page then read Not deployed / On 0 live technology assets, the Deployed on card said "Not installed on any technology asset, so it isn't checked for vulnerabilities…", and Next review read "Paused while not deployed". The default list dropped it (15 shown, "3 not deployed hidden").
    3. Decommissioned asset: I made a test asset (AST-72), installed PHP on it, then decommissioned it. PHP stayed Not deployed and the card read "Not installed on any live technology asset…", with AST-72 listed and marked Decommissioned.
    4. Security Feed: CVE-2026-126714 (PHP) was "Possibly affects us" on 1 system (AST-32). About 5–7 minutes after the removal, the match was withdrawn. The status pill had gone, and the page said under "Why it doesn't match what we run": "No longer installed: PHP · 8.2.20 (SFT-15) isn't installed on any live technology asset, so it isn't matched."
    5. Installing again: I added PHP back to AST-32 (licence count 1, as before). It read Deployed and was back in the default view (Next review back to 3 Nov 2027). About a minute later the match returned ("2 Dec 01:30 Possibly affects us — Compass") naming Systems: AST-32 only. The decommissioned AST-72 wasn't named.
    6. This build's Browser smoke was green.

    Worth Steve's eye (not in Done when):
    - On Security Feed ▸ Products, PHP's Systems column read 2 while it was on live AST-32 and decommissioned AST-72. That count seems to include decommissioned assets, though the match itself didn't.
    - On a decommissioned asset the Installed software rows have no Remove button. The decommission dialog says "its links can still be removed", but I couldn't take PHP off AST-72; deleting the asset worked.
    - As the build note says, the withdrawn match's original 19 Nov "Possibly affects us" line is gone from the item's history.

    Left as found: AST-72 deleted, and PHP back on AST-32.
    Screenshots: ~/compass-uat/sprint-136/COM-2338/ (COM-2338-1 to -8).
assignee: steve
label:
- improvement
priority: medium
task_status: review
---
**Independent** (a list default and a rule in the Security Feed's matching, with no change to what's stored). If withdrawing an open match turns out to need a new state, it joins the end of the chain. Amends ADR 0139 §7 (*Everything we run* means what is deployed). Steve, 1 Dec, testing production.

## Steve's view
Software is kept per product and major version (Edge 158, Edge 159), and that's useful: it shows which versions are installed across the estate. The problem is software that's **no longer installed** hanging around, which every piece of software does eventually. Software that's no longer in use shouldn't show on the Software list or bring vulnerabilities into the feed. It isn't deleted, because it may be installed again somewhere.

## What's there now
- A software entry is **Deployed** when it's installed on at least one live technology asset, whether typed in or found by the agent or a cloud. Otherwise it's **Not deployed**. That's worked out, never typed.
- Inventory ▸ Software lists everything, with a **Deployment** filter (Deployed / Not deployed) that starts empty.
- The Security Feed's **Everything we run** rule matches every entry with a confirmed product link, **whether or not it's deployed**. It also counts installations on **decommissioned** assets as places it runs.
- Production today: all 31 of Moneypenny's software entries are Deployed, so nothing disappears on release.

## What people see
- **Inventory ▸ Software opens on Deployed.** The Deployment filter starts on *Deployed*, with *Not deployed* and *All* as the other choices. A line under the list says how many it leaves out ("4 not deployed hidden · Show"), and Show switches the filter. The choice stays in the address, as filters do now, so a saved or shared link keeps it.
- **Not deployed software is kept, not deleted.** Its page, history and licences stay. When it's installed again, whether typed in or found by discovery, it's Deployed again and back in the default view, with nothing to restore.
- **The Security Feed matches only deployed software.** *Everything we run* uses software installed on at least one live asset. Installations on decommissioned assets don't count, and the systems a match names are live ones only.
  - An open **possibly affects us** match on software that's no longer deployed is withdrawn ("No longer installed"), and leaves the Security Feed's to-dos. If the software is installed again, the match comes back.
  - **Vulnerabilities already raised** are left as they are, because each one names a system and closes in its own way. The page says "No longer installed on this system" where that's true.
  - Unchanged: the exact Windows and Linux matching (ADR 0188), which is per server and never used the register, and the explicit **Product + versions**, **Whole vendor** and **Keyword** watch-list rules, which a person set on purpose.
- **Review reminders pause** for software that isn't deployed, and start again when it's installed again (decided, so stale entries don't create work).
- **Typed-in software** counts as Deployed when it's linked to any live technology asset, including a SaaS service's own asset. Software typed in with no technology asset reads Not deployed and is hidden by default, and its page says so: "Not installed on any technology asset, so it isn't checked for vulnerabilities."
- **Polaris**: listing software defaults to Deployed and says how many not-deployed entries it left out. Its Security Feed answers follow the same rule.

**Done when:** on staging, as E2E Admin A in E2E Test Company: Inventory ▸ Software opens on Deployed with "n not deployed hidden", and Show lists them; removing a software's last installation hides it from the default view, and installing it again brings it back; the Security Feed has no *possibly affects us* match for a not-deployed product with a confirmed link, and a match that existed is withdrawn as "No longer installed"; an installation on a decommissioned asset neither deploys software nor appears in a match's systems; and the Browser smoke crawl still walks Inventory ▸ Software and the Security Feed.