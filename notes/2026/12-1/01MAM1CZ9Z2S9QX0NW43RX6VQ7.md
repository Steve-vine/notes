---
id: 01MAM1CZ9Z2S9QX0NW43RX6VQ7
created: 2026-12-24T12:46:15.871891Z
updated: 2026-12-27T09:48:50.639748Z
type: task
title: Saving an asset rule on a large company times out and holds up other work
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2711
sprint: shmmcvn
comments:
- id: 01MAM1XSX5EHPY3JVQMP6KHAVW
  author: Steve Vine
  at: 2026-12-24T12:55:27.397637Z
  text: 'Seen on production: the second (retried) save of the images rule committed ~15 minutes later, after the first had finished, leaving a duplicate rule "container images matching * from Aikido · Issues in containers" with 0 targets and 0 assets. Harmless (the first takes everything) but it must be deleted on screen, and saving the same rule twice must be refused. Each save also held the company''s Security Feed jobs back for several minutes.'
- id: 01MAM25FB1QSG6QPRHVC51ZHWV
  author: Steve Vine
  at: 2026-12-24T12:59:38.721381Z
  text: 'Worse than a harmless duplicate rule: the late second save ALSO made a second set of the 61 container images. Production now has 122 image assets: each image twice (e.g. chinwag/builder is AST-266 and AST-327). One copy of each has the Aikido source pill ("detected by Aikido · Issues in containers"); the other (AST-266 and its siblings) has no source ("nothing checks it") and makes up the 61 "not assessed" images on the Coverage card. Both copies report the same open vulnerability count (231 for chinwag/builder), and the Overview''s by-system list shows both, so the count may be read by name. Coverage still says 6,136 detected image findings, so the findings themselves don''t look doubled. Cleanup needed: delete the 0-target duplicate rule and the 61 image assets no source sees, after checking each holds no vulnerability. Polaris can''t tell the two apart by reference (vulnerabilities_list''s system takes a name only, and "AST-266" is refused).'
- id: 01MAM809BQ07PJJA0HKNZ3FYSB
  author: Steve Vine
  at: 2026-12-24T14:41:40.215501Z
  text: |-
    **Pre-UAT: Passed** (staging 7e8d2d576, 24 Dec 14:25, E2E Admin A in E2E Test Company). PR #2699, migration 1074.

    - Vulnerabilities ▸ Settings ▸ Add an asset rule "uat-com2711/*" → Container image. The preview said nothing waiting fits. **Save rule closed the window at once**, and the row showed **"Making assets…"**. Within seconds, with no reload, it changed to **"Made 0 assets for 0 targets · Now 0 assets, 0 targets"**, and it still read that after a fresh page load.
    - Saving the same rule again in capitals ("UAT-COM2711/*") was **refused: "This company already has that rule: rule 1, 'targets matching uat-com2711/* become container images'."** It made one request, which got a 409, and saved nothing. The message showed twice, which is now COM-2712: an old double message, fixed separately.
    - Remove: "Rule removed; the 0 assets it made stay." E2E is back to no asset rules.
    - Migration on staging: at 1074. Test Company's four asset rules are intact and read done. The tidy removed nothing, which is right because staging had no duplicates.
    - Screenshots: ~/compass-uat/sprint-144/COM-2711/

    **Couldn't check:**
    - **Polaris:** the staging connector still has the old tool list, so the new save wording and Try again tool need a reconnect.
    - **The tidy on production's 61 duplicate images and the duplicate rule:** this runs only with the next release. It was proved by the migration test on seeded duplicates.
    - **Speed at Moneypenny's size:** proved by tests, including two runs at once making each asset once.
assignee: steve
label: null
priority: high
task_status: done
---
Found on production 24 Dec, setting up 0.56.0 for Moneypenny. On the chain (migration + API).

**What happened:** saving the asset rule "Aikido · Issues in containers → container images" (61 targets, 19,597 findings) ran entirely inside one request (save the rule, make the assets, place every Unmatched target, bring their findings into the register), about 8 minutes on Moneypenny, so Polaris timed out at 60 seconds. A retry ran alongside it and committed 15 minutes later, leaving a duplicate rule and a second set of the 61 container images (e.g. chinwag/builder is both AST-266, holding nothing, and AST-327, holding the targets).

**Done when:**
- Saving an asset rule saves it at once; making its assets and bringing their findings in happens in the background, with the rule showing Making assets…, Made N assets for N targets, or what went wrong with Try again. The screen and Polaris both show it.
- Two placing runs on one company (a rule, a feed read) can never make the same asset twice.
- The same rule can't be saved twice (refused in words, and guarded in the database).
- A one-off tidy removes duplicate rules and the duplicate assets that hold nothing while their same-named twin holds the targets (on production: the 61 empty images and the 0-target images rule). Nothing with anything attached is touched.
- Change-log line; tests including a migration test on seeded duplicates.