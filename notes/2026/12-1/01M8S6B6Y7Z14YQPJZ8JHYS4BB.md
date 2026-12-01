---
id: 01M8S6B6Y7Z14YQPJZ8JHYS4BB
created: 2026-12-01T16:17:29.543527Z
updated: 2026-12-01T16:17:33.402467Z
type: task
title: The Browser smoke's menu walk sometimes times out clicking a page in the Compass menu, turning a healthy staging deploy red
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2350
sprint: s5b5ggc
assignee: steve
label:
- bug
priority: medium
task_status: backlog
---
**Independent** (test suite only). Found 1 Dec while building COM-2221.

The red staging deploys since 29 Nov weren't the time limit (COM-2221). In "every screen opens for viewer (2 of 3)" on 30 Nov 08:47 and 13:51, and "Admin A (2 of 3)" on the on-demand run 46686116704 (1 Dec), one step timed out after 15 s while clicking a page in the Compass menu (`app/e2e` crawl.ts:104), on Frameworks, Reports and Evidence. Run on its own, the same page opens. It looks like the walk clicks before the floating menu (ADR 0152) has finished opening or filtering, or while the item is still moving.

## What changes
- The menu walk waits for the menu to settle and the item to be ready before clicking, the way a person would. Where a click is retried, it's because the item wasn't ready, never to hide a real failure.
- A page that really doesn't open still fails, and names the page.

**Done when:** three on-demand Browser smoke runs in a row pass the menu walk for every account, and a deliberately broken menu entry still fails with its page named.