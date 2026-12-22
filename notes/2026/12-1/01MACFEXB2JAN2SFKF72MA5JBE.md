---
id: 01MACFEXB2JAN2SFKF72MA5JBE
created: 2026-12-21T14:18:04.002321Z
updated: 2026-12-22T10:55:45.770435Z
type: task
title: '[5.2] Software on a release line with no fix coming reads "Out of support, no fix", not Not patched forever'
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2677
sprint: shmmcvn
blocked_by:
- 01MACFDTR1AGW4HSBA22JXH9HD
- 01MACFE33D8CXC4BM9V395DJN2
comments:
- id: 01MACJXXTEHXR5FB84CCMDQH85
  author: Steve Vine
  at: 2026-12-21T15:18:41.742297Z
  text: 'End of route (stages 5–7): one session, started once both tracks are finished. Not yet assigned.'
- id: 01MADMSJBDRMCV2FVDWXT2TVTA
  author: Steve Vine
  at: 2026-12-22T01:10:30.509484Z
  text: |-
    Built: PR #2669, now targeting main with auto-merge on. Migration 1071_out_of_support. Not merged yet: the dependency scan fails on every PR because of a new Pillow advisory with no fix (see COM-2685, PR #2673, which waits on you).

    What it does: when software is on a release line its catalogue entry says is out of support, and the advisories against it have no fix for that line, Compass raises one "Out of support, no fix" vulnerability per machine and product. It lists the CVEs, known-exploited ones first, and says to upgrade to a supported release, naming the supported lines.
    - It has its own fix-by target: Vulnerabilities ▸ Settings, "Fix Out of support, no fix within N days", 90 to start, counted from when it was first seen. Turning it off means no fix-by date.
    - It shows as its own card on the Overview and as a Register filter.

    Settings: none needed on deploy. It is raised only when "Raise inferred findings" is on (COM-2676).

    Calls I made:
    - Whether a line is out of support comes from the catalogue's dates for that line, otherwise the entry's own (extended support if it has it, else mainstream). A product with no end date is never out of support.
    - A finding that is Confirmed, or Possible only because the advisory doesn't state the line, qualifies.
    - .NET on laptops now maps to the .NET runtime product. Discovery calls it just ".NET".
- id: 01MAEP96KA759J6E21KDKWTW6R
  author: Steve Vine
  at: 2026-12-22T10:55:45.77019Z
  text: |-
    Pre-UAT pass, 22 Dec (staging d8ad002dc), E2E Test Company as E2E Admin A: Passed for what's on screen. Couldn't check one being raised.

    Steps and what I saw:
    - Vulnerabilities ▸ Settings: "Fix Out of support, no fix within [90] days" is on, with its explanation (one per machine and product, listing the CVEs, its own fix-by date from when first seen; off, it has none).
    - The Overview card "Out of support, no fix" reads 0, "Upgrade to a supported release".
    - The Register Kind filter has "Out of support, no fix (0)".
    - The inference preview (COM-2676) says it would raise 0 Out of support, no fix. Nothing in E2E is on an out-of-support line with unfixed advisories while inference is off, so none exist to open.

    For Steve: on production, after turning on inference, check the card and one finding's CVE list.

    Screenshots: ~/compass-uat/sprint-144/COM-2677/
assignee: steve
label:
- feature
priority: medium
task_status: review
---
**Route stage 5: inference rebuilt.** Needs [4.2] and [4.3].

**Why**
CVE-2026-96957 marks all 260 .NET 9 devices affected, because .NET 9 is out of support and no 9.x fix will come. Patch tools see nothing to install, so it looks fine there, and inference shows it as unpatched indefinitely. Neither tells the real story: the fix is to move to a supported release.

**Done when**
- Where an affected release line is out of support (from the catalogue's support dates per line) and the advisory has no fix for it, the finding reads **Out of support, no fix**. Its remedy is "upgrade to a supported release (…)", and it has its own fix-by target in the company's settings.
- One such finding per asset and product, listing the CVEs, rather than one per CVE.
- It's counted and filtered on its own on the Overview and the Security Dashboard.
- Detecting sources that report nothing for an out-of-support product don't hide it: support comes from the catalogue, not from the patch tool.