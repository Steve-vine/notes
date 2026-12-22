---
id: 01MAEPBJT96ZQGAQENTN0DFCJD
created: 2026-12-22T10:57:03.817943Z
updated: 2026-12-22T12:04:17.36704Z
type: task
title: 'Raise inferred findings: the preview would raise 136,170 Confirmed on 33 E2E machines (about 4,000 each), far more than Confirmed should allow'
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2689
sprint: shmmcvn
comments:
- id: 01MAET6NTQV2J8TSGZEXEXRYX3
  author: Steve Vine
  at: 2026-12-22T12:04:17.366877Z
  text: |-
    Merged: PR #2674 (0234dc318). No migration.

    **Cause: the E2E fixtures, not the matching.** The count is accurate for the software those machines claim to run.
    - 28 E2E devices report Google Chrome 131.0.6778.140, from December 2024. Staging's Security Feed runs to Chrome 159.0.8154.112 and holds 5,094 Chrome advisories. 4,799 of them are fixed in a version after 131.0.6778.140, and 15 of those are known exploited.
    - Chrome has a single release line, so a fix in any newer version is Confirmed for an older one. No detecting source covers Chrome on those devices.
    - 28 machines × about 4,800 advisories ≈ 134,000. That's nearly the whole 136,170.
    - Most of the rest:
      - Microsoft 365 Apps 16.0.18227.20162 on 23 devices: 99 Confirmed. A further ~1,700 are only Possible, because the advisory says "all versions" or its fix is a web page; these aren't counted.
      - Java 8 Update 381 (4 devices), 7-Zip 19.00 / 23.01, and macOS 15.2 / 14.7.1 (5 devices).
    - Windows 11 isn't inferred at all: it has no Security Feed name. Server software adds very little.

    **On a realistic machine**, the same Chrome advisories give:
    - 0 for the current Chrome (159.0.8154.112);
    - 68 for one about a fortnight old (159.0.8154.58);
    - 324 for one about a month old (158.0.8127.107).

    So a fleet that keeps Chrome up to date raises little. One that's two years behind raises thousands per machine, and those findings are real.

    **What changed:** under its total, the preview now shows where the count comes from:
    - "Where it comes from": the top products, each with how many it would raise, how many are only Possible, how many machines, and the most common versions;
    - "Advisories on the most machines": Confirmed first, with known-exploited ones marked.

    A large number can now be understood before saving. No matching change and no benchmark case, since nothing was wrong.

    Not done: refreshing E2E's fake laptops to a current Chrome. That's staging data, so it's left to the coordinating session. Not on staging yet.
assignee: steve
label:
- bug
priority: high
task_status: review
---
Found in the pre-UAT pass on 22 Dec (staging d8ad002dc), E2E Test Company, while checking COM-2676.

**What happens**
On Vulnerabilities ▸ Settings, the preview for **Raise inferred findings** says it would raise **136,170 Confirmed** findings across **33 machines**, about 4,000 per machine. Nothing was saved.

**Why it matters**
Under ADR 0203 §4, Confirmed means the product, the release line and the standard version all agree with the advisory. Few apps on a machine should meet that bar, and nothing it covers should be inferred at all (§3). Thousands per machine suggests one of these:
- inference is judging products a detecting source already covers;
- an advisory's range is being read as "every version";
- findings are counted per CVE where §9 says one per asset and product;
- or the E2E software fixtures are unrealistic.

Switching this on anywhere at this volume would undo what the sprint is for.

**Done when**
- The cause is found and stated. If it's the E2E fixtures, say so, show a breakdown (top products and advisories behind the count), and show what the same preview gives on a realistic machine.
- If it's a matching fault: it's fixed, a benchmark case guards it (ADR 0203 §10), and the preview's count on E2E is plausible and broken down by product, so a person can judge it before switching on.
- The preview shows its top products and advisories, so a large number can be understood before saving.