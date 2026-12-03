---
id: 01M8XW8XZ2WGM0E8E8MDXC3PPB
created: 2026-12-03T11:57:41.218833Z
updated: 2026-12-03T12:30:29.928656Z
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
assignee: steve
label:
- bug
priority: high
task_status: active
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