---
id: 01MAWSE0232K6S4EJPD2ZAF832
created: 2026-12-27T22:20:10.691721Z
updated: 2026-12-27T22:20:22.329641Z
type: task
title: 'Browser smoke walks Discovered as the new model shows it: Resources and Products views, the tab''s own count'
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2744
sprint: shmmcvn
assignee: steve
label:
- bug
priority: high
task_status: active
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