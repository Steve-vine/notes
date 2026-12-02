---
id: 01M8S6B6Y7Z14YQPJZ8JHYS4BB
created: 2026-12-01T16:17:29.543527Z
updated: 2026-12-02T00:49:53.637419Z
type: task
title: The Browser smoke's menu walk sometimes times out clicking a page in the Compass menu, turning a healthy staging deploy red
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2350
sprint: s5b5ggc
comments:
- id: 01M8T1TFQZ24N15SKDBTVWNNXM
  author: Steve Vine
  at: 2026-12-02T00:17:41.631094Z
  text: |-
    Built and merged: PR #2366 (607ec95f9 on main). Test suite only (app/e2e crawl).

    **Cause** (from the trace of run 46686116704):
    - The walk lists every page in the Compass menu, group by group, before opening them.
    - Partway through that listing, the pinned pages arrived. The menu gained its pinned row and, being centred, moved down about 50 px.
    - The pointer was still resting where it had clicked Automation, which was now over Assurance, and hovering a group shows its pages.
    - So Assurance's pages were recorded as Automation's, and the walk later waited 15 s for Evidence under Automation, where it never was.
    - The 30 Nov failures on Frameworks and Reports have the same signature.

    What changes:
    - After opening the menu, the walk waits for it to settle: no movement for 400 ms and no request open, for up to 5 s.
    - It reads and clicks only the pages under the group it chose. If another group's pages are showing, it clicks the group again; that's the only retry.
    - A page its group doesn't offer fails within 10 s, saying "<page> in the Compass menu's <group> group", in a step named after the page. A page that doesn't open still fails as before.

    Proof:
    - **Three on-demand runs in a row** passed all 20 menu walks (every account, every part): 46770977266, 46773540308 and 46775623218.
    - **A deliberately broken entry** ("No such page" in Playbook, run locally against staging, not committed) failed with "No such page in the Compass menu's Playbook group". Screenshot: /home/steve/.claude/jobs/4957d961/tmp/com2350/broken-entry.png
    - All three runs were red on one unrelated check, "Inventory ▸ Discovered, both views". It expects COM-2336's new tab count, which staging's older build doesn't have yet, and should clear once this sprint is on staging.
- id: 01M8T3NEF5CCACSR3NWSG221ZN
  author: Steve Vine
  at: 2026-12-02T00:49:53.637199Z
  text: 'Pre-UAT: **Passed** (staging 958a8994e, 2 Dec). Three on-demand Browser smoke runs in a row passed every menu walk for every account: 46770977266, 46773540308 and 46775623218. The deploy''s own smoke then passed 42 of 42 checks, including every menu walk, so no menu-click timeout. A deliberately broken entry fails naming its page and group (screenshot in the build comment).'
assignee: steve
label:
- bug
priority: medium
task_status: review
---
**Independent** (test suite only). Found 1 Dec while building COM-2221.

The red staging deploys since 29 Nov weren't the time limit (COM-2221). In "every screen opens for viewer (2 of 3)" on 30 Nov 08:47 and 13:51, and "Admin A (2 of 3)" on the on-demand run 46686116704 (1 Dec), one step timed out after 15 s while clicking a page in the Compass menu (`app/e2e` crawl.ts:104), on Frameworks, Reports and Evidence. Run on its own, the same page opens. It looks like the walk clicks before the floating menu (ADR 0152) has finished opening or filtering, or while the item is still moving.

## What changes
- The menu walk waits for the menu to settle and the item to be ready before clicking, the way a person would. Where a click is retried, it's because the item wasn't ready, never to hide a real failure.
- A page that really doesn't open still fails, and names the page.

**Done when:** three on-demand Browser smoke runs in a row pass the menu walk for every account, and a deliberately broken menu entry still fails with its page named.