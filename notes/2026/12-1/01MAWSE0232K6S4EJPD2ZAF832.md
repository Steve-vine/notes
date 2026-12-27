---
id: 01MAWSE0232K6S4EJPD2ZAF832
created: 2026-12-27T22:20:10.691721Z
updated: 2026-12-27T23:03:02.158974Z
type: task
title: 'Browser smoke walks Discovered as the new model shows it: Resources and Products views, the tab''s own count'
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2744
sprint: shmmcvn
comments:
- id: 01MAWTDAQ887Q64F8PNB8F3BDV
  author: Steve Vine
  at: 2026-12-27T22:37:17.416068Z
  text: |-
    PR #2736 merged to main as 3a9bc6d2a: https://github.com/RootCause-IT/compass/pull/2736

    Test-only fix for COM-2682. The Browser smoke failure (run 52177214040) was in the smoke check itself. The app was fine.
    - The Discovered crawl now walks Resources, and Products (the software map) in each of its views: To map, Versions to read, Products, Waiting for approval, Earlier rules.
    - The tab's count is checked as the resources alone ("Discovered" or "Discovered 12"). The old "0/54" form now fails.
    - Each old Discovered ▸ Software link (plain, In Inventory, Discarded, Rules) must land on the software map (Earlier rules for Rules) without an error.
    - Read only. No other browser test referred to the retired screens.

    Verified: e2e typecheck, lint and prettier pass. I ran the new crawl against staging (on 3c7fd217c) as E2E Admin A, and all 10 screens and redirects passed. CI was green.

    Not deployed. The next staging deploy's Browser smoke will confirm it.
- id: 01MAWVWEZQE8TK7W0WVJHZEMG1
  author: Steve Vine
  at: 2026-12-27T23:03:01.878906Z
  text: '**Passed.** Staging 3a9bc6d2a (27 Dec, 23:02): Browser smoke 44 of 44, staging run 52182495005. The crawl walks Discovered ▸ Resources and every Products view, and each old Discovered ▸ Software address lands on its replacement. Goes out in v0.66.0 with COM-2682.'
assignee: steve
label:
- bug
priority: high
task_status: review
---
**Fix-forward for COM-2682** (#2735, 3c7fd217c). Found when it was deployed to staging on 27 Dec at 22:17: Browser smoke failed 1 of 44 (run 52177214040).

**What's wrong**
- `app/e2e/src/crawl.ts` `crawlDiscoveredViews` still walks the old Discovered views: Software, In Inventory, Discarded and Rules.
- It also expects the Discovered tab to read "Discovered x/y" (resources/software).
- COM-2682 retired Discovered ▸ Software: the tab counts resources only, and the software views now redirect to Products (the software map) and Earlier rules.
- The failing check is "every screen opens for admin a (1 of 3)": "The Discovered tab counts resources/software".

**Fix**
- Update the crawl to walk Discovered as it now is: Resources and Products, and Earlier rules if it is its own view.
- Check that the tab shows the count it now shows.
- Check that each old Software address lands on its replacement (the redirect), not on an error.
- Test only: no app change unless the crawl shows a real defect. If it does, stop and report.

**Done when**
- Browser smoke is green on staging with COM-2682.
- The crawl still reads every Discovered view and changes nothing.

Independent: test only, no migration, no API change.