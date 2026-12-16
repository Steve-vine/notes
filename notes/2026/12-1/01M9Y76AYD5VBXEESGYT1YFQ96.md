---
id: 01M9Y76AYD5VBXEESGYT1YFQ96
created: 2026-12-16T01:24:12.365673Z
updated: 2026-12-16T15:08:36.409734Z
type: task
title: Version match never closes a vulnerability found on a server that has since gone
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2576
sprint: szastez
comments:
- id: 01M9ZJ15AYY1416S1HGTHKG59T
  author: Steve Vine
  at: 2026-12-16T13:52:51.549805Z
  text: '16 Dec: Steve hit this while testing v0.49.0. The replaced Twingate connectors'' vulnerabilities still count in AST-183''s open total. COM-2578 (the Instance filter offers gone machines and errors when one is chosen) depends on this one for its count check, so build them together.'
- id: 01M9ZPBTY8K2TW23V4MZB37941
  author: Steve Vine
  at: 2026-12-16T15:08:35.656536Z
  text: |-
    Done — merged in PR #2568. Going to staging with COM-2578.

    What happens now:
    - **A server that has gone** (a replaced connector, say) has its Version match vulnerabilities closed at the next hourly run, as **Fixed: the server tgc-1 is gone (since 12 Dec 2026)**. The history line names the server too.
    - **A vulnerability on several servers** stays open while a live one still lacks the fix, and closes as usual when that one is fixed.
    - **A server that comes back** still lacking the fix reopens it, as any fix does.
    - **A server that just wasn't read this time** (no packages answered yet, say) is left alone. Only gone ones close.
    - **A company whose servers have all gone** is still run, so theirs close too.
    - Other sources' findings are unchanged.

    Checks: 3 new integration tests (one gone server, closing and reopening when it returns; one gone and one live; one merely not read). All 12 Version match tests and 84 related source tests pass. CI green.
assignee: steve
label:
- bug
priority: medium
task_status: review
---
Found while building COM-2575 (16 Dec 2026).

## What's wrong
Version match vulnerabilities ("a Windows build missing Microsoft's fix", "a Linux package older than its distribution's fix") are raised one per CVE per server, and close when the next read shows the fix (ADR 0188). When a server goes, for example a Twingate connector replaced with a new instance on AWS, nothing reads it again. Its vulnerabilities stay **open** for good and count against the asset, although the machine no longer exists. VUL-5321 looks like one.

## What people see after the fix
- A Version match vulnerability whose only server is gone closes as **Fixed: the server is gone**, at the next run after the server is marked Gone. Its history says which server and when it went.
- A vulnerability on several servers stays open while any live server still has it, and closes when the last live one is fixed or gone.
- If the server comes back (Restore, or discovery sees it again) and still lacks the fix, the vulnerability reopens as today.
- Other sources' findings are unchanged; each closes by its own rules.

## Done when
- [ ] On production, AST-183's gone connectors' Version match vulnerabilities close at the first run after deploy, and the live connectors' stay.
- [ ] Tests: one gone server; one gone and one live; a gone server restored.

## Notes
- Code: `core/security_feed/version_match.py` reads only live resources (`gone_at IS NULL`) and closes only within the scopes it covered, so a gone resource's findings are never revisited. Close (or mark gone) the findings whose target is a gone resource, within the same rules.
- Probably **independent**: no migration and no API change.