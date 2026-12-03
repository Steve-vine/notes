---
id: 01M8XW8XZ2WGM0E8E8MDXC3PPB
created: 2026-12-03T11:57:41.218833Z
updated: 2026-12-03T16:33:03.428203Z
type: task
title: 'Polaris''s missing-fixes answers come back a sensible size and never restart the API: the company''s missing fixes and one server''s details both answer, worst first, with a way to ask for more'
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2401
sprint: s5b5ggc
comments:
- id: 01M8XY50H8X94DHEJXJXFDCSN9
  author: Steve Vine
  at: 2026-12-03T12:30:29.928498Z
  text: |-
    Addition from Testing, 3 Dec ~12:40, agreed with Steve: the Patch level box must appear quickly.

    After datadogmonitor's clean-up (only kernels 6.8.0-151 and the 149 fallback left), its technology asset's **Patch level box took nearly a minute to appear**, then showed 14 missing fixes. The rest of the page was already there. It looks as if the patch level is worked out from scratch on every page load, across every kernel fix Ubuntu has published for 24.04.

    Wanted:
    - **Patch level appears within 2 seconds** on the technology asset, and in Polaris's answer for one server.
    - Work it out **when the server is read**, and again when the Linux distributions or Windows source reads new fixes. Keep the result: the count, by severity, the oldest, known exploited, and the list. The page and Polaris read what was kept, never re-judge on view.
    - The missing-fixes list (screen and Polaris) reads the kept results too, so the company-wide list doesn't re-judge every server either.

    Done when (add to the task's): datadogmonitor's Patch level shows within 2 seconds of opening the page on production.
- id: 01M8Y2D9EQA2TX87CVPNENSH9S
  author: Steve Vine
  at: 2026-12-03T13:44:55.511346Z
  text: |-
    Built: PR #2413, merged to main 3 Dec (3046d25b5). Migration 1002 keeps each server's judged patch level and its missing fixes. Includes your addition: the Patch level box appears within 2 seconds.

    What you'll see:
    - **Polaris, the company's missing fixes:** the totals first (how many, by severity, known exploited, the oldest, each server's own counts), then the worst 50: known-exploited first, then severity, then longest available. It says "Showing 1 to 50 of 112,839: ask for page 2 for the next 50, or narrow it to one server, one severity or exploited only".
    - **Polaris, one server** (e.g. datadogmonitor): its patch level as a summary (missing by severity, known exploited, the oldest) and its worst 20, pointing to the narrowed list for the rest. COM-2403's lines are kept: running kernel, Reboot to finish, old-kernel and leftover notes, undated fixes.
    - **Other Polaris lists that could grow without limit** are capped and say "showing N of M": who is exposed, server checks, software suggestions and where software is deployed, technology assets and their discovered resources, discovered secrets, where an issue is, and unmatched findings.
    - **Patch level card:** "Missing security fixes (N)" with the worst 20, then "Show 50 more" a page at a time. Fixes with no fix yet page the same way.
    - **Nothing is judged when someone looks.** The card, the Server agent page, CHB-24 and Polaris all read the kept result, a page at a time.
    - A server not yet judged goes by its last update and says "its security fixes haven't been worked out yet". Every server shows this for up to about ten minutes after the release.

    When a server is judged:
    - when its packages, build or running kernel change (within about five minutes);
    - when the Linux distributions, Microsoft or known-exploited sources bring new or changed items, or are switched on or off;
    - every ten minutes, for any server never judged or judged under different rules.

    A release that changes the rules is caught up by itself within about ten minutes; one that doesn't change them judges nothing. Judging reuses the existing rules, including COM-2403's.

    Tested: a test with many thousands of missing fixes shows the answer is capped, says how many, and offers more. Another proves viewing doesn't re-judge, and that the patch level answers in under 2 seconds. The unit suite and the feed, server agent and capped-Polaris integration files pass. CI was green.

    To try in production after release:
    - Wait about 10 minutes for the first judgement.
    - Ask Polaris for the company's missing fixes, then for datadogmonitor's details. Both should come back capped with "ask for more", and the API logs should show no new "Started server process".
    - Open datadogmonitor's asset: the Patch level box should appear within 2 seconds.
    - The first judgement of datadogmonitor runs on the worker and may take about a minute. Worth watching the worker's memory while it does.
- id: 01M8YC14Y4S0W8YG9M46WZ05ZZ
  author: Steve Vine
  at: 2026-12-03T16:33:03.427961Z
  text: |-
    Pre-UAT on staging (7aa8d8413, E2E Test Company): **Passed**

    **Polaris** (through Polaris on staging):
    - Company missing fixes gives the totals first: 67 fixes, by severity, each server's counts and the oldest.
    - Then 50 rows ending "Showing 1 to 50 of 67: ask for page 2 for the next 17, or narrow it to one server, one severity or exploited only."
    - Page 2 ends "Showing 51 to 67 of 67: the last page."
    - Narrowed to srv-rig-ubuntu, it gives 35.
    - One server's details give a summary and "Showing the worst 20 of 35 missing fixes: for the rest, a page at a time, use … server_name 'srv-rig-ubuntu'."
    - The API had 0 restarts from 16:02 to 16:32 UTC.

    **Screen** (E2E Admin A), from opening each server's Security tab to the Patch level box filled in:
    - Ubuntu 0.89 s (the patch-level answer itself 232 ms), Rocky 0.75 s, the Windows server 1.56 s.
    - Ubuntu shows "Missing security fixes (35)", "Showing the worst 20 of 35." and "Show 15 more"; pressing it lists all 35. "No fix available yet (68)" shows "Show 48 more".
    - No "haven't been worked out yet" anywhere.
    - No test server has more than 70, so a literal "Show 50 more" didn't appear; the button names what's left.

    Watch: the staging connector's copy of Polaris's tool list didn't yet show the new paging and narrowing options, though Compass accepted them. If Polaris in claude.ai doesn't offer "page 2" after release, reconnecting the Compass connector should refresh it.

    Files: ~/compass-uat/sprint-136/COM-2401/ (polaris-missing-fixes.txt, kubectl-baseline.txt, kubectl-after.txt, patch-level-ubuntu-worst-20.png, patch-level-rocky.png).
assignee: steve
label:
- bug
priority: high
task_status: review
---
**Independent.** Found 3 Dec on production. Priority high: it took the production API down twice.

## What happened
- After the Linux distributions source read, datadogmonitor (AST-176) shows **112,839 missing fixes**; see the separate task about that count. Polaris then asked production for:
  - **every missing fix across the company** (the missing-fixes list) at about 11:19;
  - **datadogmonitor's details** (the agent server answer, which includes its patch level) at about 11:21.
- Each time the API started building one enormous answer. The connection dropped partway through (nginx: "upstream prematurely closed connection"; Cloudflare: 502), and **the API process restarted** at 11:20:23 and 11:21:17, almost certainly out of memory. Anything else that pod was serving at that moment failed. It recovered both times.
- The same server-details request answered fine that morning, before the server had any judged fixes. So any server with many missing fixes can do this, and Windows and Linux together will be worse.

## What Steve wants
- **Company missing fixes (Polaris):**
  - totals per server and per severity, and how many are known exploited;
  - then the **worst 50 fixes**: known-exploited first, then severity, then longest available;
  - a way to ask for the next 50, or to narrow to one server, one severity or exploited only.
- **One server's details (Polaris):** its patch level as a summary (how many missing, by severity, the oldest, known exploited) and its **worst 20 missing fixes**, not every package. Use the missing-fixes list narrowed to that server for the rest.
- **Every Polaris answer that could grow without limit** (lists of fixes, packages, findings, software) has the same guard. An answer that would be too big comes back cut down and says so ("showing 50 of 112,839: ask for the next 50 or narrow it"). It is never built in full first.
- The screens are checked too. The technology asset's Patch level and any missing-fixes list page through results rather than loading everything, and don't strain the API.

## Done when
- On production, with datadogmonitor as it is now: asking Polaris for the company's missing fixes and for datadogmonitor's details both return answers. The API doesn't restart (no new "Started server process" in its logs).
- A test covers a server with many thousands of missing fixes: the answer is capped, says how many there are, and offers more.