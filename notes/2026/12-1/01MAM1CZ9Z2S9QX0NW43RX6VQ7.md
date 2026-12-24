---
id: 01MAM1CZ9Z2S9QX0NW43RX6VQ7
created: 2026-12-24T12:46:15.871891Z
updated: 2026-12-24T13:05:38.875963Z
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
assignee: steve
priority: high
task_status: active
---
