---
id: 01MAY02XCZZXH9QRW1CYDZ9HXP
created: 2026-12-28T09:35:41.983564Z
updated: 2026-12-30T20:20:05.244093Z
type: task
title: Join a server to its device by hand when Compass can't tell they're the same machine
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2756
sprint: st5307n
comments:
- id: 01MB46SWBTC46D4HHFYQHGSVSA
  author: Steve Vine
  at: 2026-12-30T19:28:32.634495Z
  text: |-
    Built and merged (PR #2750). Not released. No migration was needed; the API changed.

    **What people can do now**
    - On a server or other machine in Inventory with no device, "Join a device…" opens a search over Inventory ▸ Devices, by name, DEV number or serial number.
    - A device that is already another asset's is listed with that asset's name and can't be picked.
    - Once joined, the asset shows the device's sources, coverage and operating system, and the device's vulnerabilities move to the asset at once, keeping their number, owner, fix-by date and history.
    - "Unlink" is now "Not the same machine". It asks for a reason, splits the two, and keeps them apart. The device's Entra ID record goes with it.
    - Compass's own matching doesn't undo a join a person made.
    - Polaris can do both. It says what would happen first and acts only when told to go ahead. This now applies to accepting a likely device too.

    **Who can:** people who can manage the Inventory register, as for the actions beside it.

    **Worth knowing**
    - Splitting sends vulnerabilities back by best match, because Compass doesn't record which ones came with the device. One placed by hand or by a rule stays on the asset.
    - When Compass joins a device by itself, the vulnerabilities still move only at each source's next read. That is from reading the code and was left as it is.
    - An asset made of several machines doesn't show the button, but the API doesn't refuse it.
    - Not tested: two people joining the same device at the same moment.

    **Checks:** 66 backend and 64 screen tests on this area passed, then the full suite on the PR. The device search took 0.8 s on a copy of staging's data. Browser check on staging to follow.
- id: 01MB49R8FW2QKHH5FZ19AFD38Y
  author: Steve Vine
  at: 2026-12-30T20:20:05.243939Z
  text: |-
    Claude's pre-UAT on staging (ae9938eac, 30 Dec): **Passed**. Signed in as E2E Admin A, E2E Test Company.

    1. AST-86 (no device) ▸ Join a device… ▸ searched "E2E-LT-0". Free devices listed first; E2E-LT-03 shown as "Already joined to AST-95" and can't be picked.
    2. Joined E2E-LT-05 (DEV-994). Its operating system, make, serial number, sources and health showed on AST-86, "Linked: By hand". Its one vulnerability, VUL-938, moved to AST-86 with the same number.
    3. Tried to join the same device to AST-76: refused, naming AST-86.
    4. Not the same machine: a reason is required. The device left, VUL-938 went back with it, and it is listed under Kept apart with the reason. It is not offered as likely.
    5. Link again: joined again, no longer kept apart.
    6. History shows each step, by E2E Admin A.
    7. Polaris, asked to join another device to AST-76: said what would happen and joined nothing.

    Not checked on staging: an open vulnerability moving (no test device has one; VUL-938 is No longer assessed), a device with an Entra ID record, joining or splitting through Polaris, and a later matching run leaving the join alone. Apart from the Polaris steps, nothing here was checked as another role.

    Left as it is: AST-86 is still joined to DEV-994. Screenshots: ~/compass-uat/sprint-146/COM-2756/
assignee: steve
label:
- feature
priority: low
task_status: review
---
**Why:** COM-2682 (v0.66.0) removed "Link device" and "Change device" from technology assets. Compass now joins a server to its device record (Intune, Entra, Automox and so on) only by itself when it's certain the identity matches, or offers "Same asset?" for a person to confirm when it's likely. A machine that fits neither case can't be joined at all. Examples: a renamed machine, or a device that reports a different name from the directory. Its device sources and findings then sit apart from the server. Nothing like this has been seen on production yet; this closes the gap before it matters.

On the chain (API and screen change); a build task for Claude.

**Done when**
- On a technology asset that is a server, an Inventory admin can choose "Join a device…", pick a device that isn't already joined to another asset, and confirm.
- The device's sources, "Seen by", coverage and findings then show on the asset, the same as an automatic join.
- The join is recorded in the activity log as made by that person, and "Kept apart" (Link again) still works.
- A joined device can be split off again ("Not the same machine"), which keeps them apart from then on.
- Polaris can do the same, with a preview first.
- Logged 28 Dec 2026 at Steve's request, from the sprint 144 finish review.