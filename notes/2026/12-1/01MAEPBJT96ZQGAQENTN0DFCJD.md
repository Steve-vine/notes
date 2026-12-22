---
id: 01MAEPBJT96ZQGAQENTN0DFCJD
created: 2026-12-22T10:57:03.817943Z
updated: 2026-12-22T13:32:19.217936Z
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
- id: 01MAEZ7VWHSXAX0BY6W99Q7AZC
  author: Steve Vine
  at: 2026-12-22T13:32:19.217276Z
  text: |-
    Pre-UAT recheck, 22 Dec (staging 83a6c5677), E2E Test Company as E2E Admin A: Passed.

    Steps: Vulnerabilities ▸ Settings. Switched on "Raise vulnerabilities inferred from installed software" to see the preview, then switched it off again without pressing Save. After reloading the page the switch reads off, so nothing was saved.

    What the preview ("Saved now, it would raise") showed:
    - Total: "136,170 Confirmed vulnerabilities, 459 Known exploited and 21,705 Possible ones to confirm, across 33 machines (one per CVE per machine), and 0 Out of support, no fix". Still high, as expected while the E2E laptops run Chrome 131.
    - "Where it comes from":
      - Google · Chrome: 129,600 to count on 27 machines (at 131.0.6778.140)
      - Apple · macOS: 4,155 to count, 2,039 Possible on 5 machines (at 15.2, 14.7.1)
      - Microsoft · Microsoft 365 Apps: 2,323 to count, 19,504 Possible on 23 machines (at 16.0.18227.20162)
      - Microsoft · Edge: 544 to count, 103 Possible on 1 machine
      - Microsoft · .NET (Runtime): 7 to count, 10 Possible on 1 machine
    - "Advisories on the most machines": CVE-2025-14174 and CVE-2025-6558 (Chrome, macOS), "Confirmed, known exploited on 32 machines", then CVE-2026-14037 / 14043 / 14044 (Chrome, Edge), Confirmed on 28 machines.
    The big number can now be understood before saving: it is almost all Chrome 131.

    Two small things for Steve, not defects:
    - Microsoft 365 Apps reads "2,323 to count". The fix comment said 99 Confirmed. "To count" may include Known exploited or count differently; worth a look when reviewing.
    - The second line reads "0 Confirmed ones have no fix yet, so isn't raised": the grammar is off ("so aren't raised").

    Screenshot: ~/compass-uat/sprint-144/COM-2689/01-inferred-preview-breakdown.png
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