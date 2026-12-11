---
id: 01M9GG384FWT0KZSD978NMAH4J
created: 2026-12-10T17:30:26.319069Z
updated: 2026-12-11T08:21:56.589037Z
type: task
title: Discovered software titles don't repeat a version the name already carries ("Java 8 Update 381 8", "Microsoft 365 Apps for enterprise - en-gb 16")
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2518
sprint: sajrxtp
comments:
- id: 01M9GJKYQGPYH35YXZ8D0T0Q5T
  author: Steve Vine
  at: 2026-12-10T18:14:30.896378Z
  text: 'Merged in PR #2510 (10 Dec). The version is left off when the name already contains it as a whole word. Part of a longer number doesn''t count: a "131" in the name doesn''t stand for 13. One naming function serves the list, the window, rules, suggestions, Activity and Polaris, so they all read the same. Grouping is unchanged. One for Steve: under the rule as written, "Microsoft 365 Apps for enterprise - en-gb" (major 16) still reads "… en-gb 16", because "16" isn''t in the name. If that should drop the 16 too, it needs a different rule. The staging tick waits for the deploy.'
- id: 01M9GPQR3D8FYMNYF1ZR02V8P8
  author: Steve Vine
  at: 2026-12-10T19:26:29.485625Z
  text: 'Staging check passed (31446d289, 10 Dec ~19:22, E2E Test Company). With Discovered ▸ Software found in Devices, the list reads 7-Zip 19, 7-Zip 23, Google Chrome 131, Java 8 Update 381 and "Microsoft 365 Apps for enterprise - en-gb 16". Polaris''s "which devices have Java 8?" gives "Java 8 Update 381", 4 devices (LT-02, 03, 06, 11 at 8.0.3810.9). Screenshot: ~/compass-uat/sajrxtp/COM-2518/discovered-software-titles.png. As expected under the rule, Microsoft 365 keeps its "16", which is still Steve''s call.'
- id: 01M9J33MQDC0Z0W88MHX2ZC9SH
  author: Steve Vine
  at: 2026-12-11T08:21:56.58883Z
  text: 'Steve, 11 Dec: keep "Microsoft 365 Apps for enterprise - en-gb 16" as it is. 16 is its real major version, and the rule stays as written. No further change.'
assignee: steve
label:
- bug
priority: low
task_status: review
---
Found in pre-UAT of COM-2501 on staging edb9fb675 (10 Dec, E2E Test Company, E2E Admin A).

## What's wrong
Discovered ▸ Software adds the major version to every title. For device software, whose names come from Windows and often already include the version, that reads badly: "Java 8 Update 381 8", "Microsoft 365 Apps for enterprise - en-gb 16". (Server software does the same; package names there rarely carry a version.)

## Done when
- [x] A title whose name already contains its major version as a word isn't given it again ("Java 8 Update 381"); others keep it ("Google Chrome 131", "7-Zip 23").
- [x] Grouping is unchanged (still once per title and major version); only the words shown.
- [x] Staging: E2E Test Company shows "Java 8 Update 381 · 4 devices".

Independent.