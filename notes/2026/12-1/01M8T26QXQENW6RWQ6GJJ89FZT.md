---
id: 01M8T26QXQENW6RWQ6GJJ89FZT
created: 2026-12-02T00:24:23.223138Z
updated: 2026-12-02T00:49:57.429476Z
type: task
title: The deploy's seed import runs out of memory seeding the control crosswalk, so the staging deploy fails after the app is up
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2358
sprint: s5b5ggc
comments:
- id: 01M8T3NH7PH2FRPXRH5EP1YGMP
  author: Steve Vine
  at: 2026-12-02T00:49:56.469971Z
  text: |-
    Built and merged: PR #2370 (958a8994e on main). `importControls.resources` is now 256Mi requested / 512Mi limit in the chart defaults.

    Pre-UAT: **Passed**. The redeploy of staging at 958a8994e (run 46779190177, 2 Dec 00:48 GMT) completed the seed import and the Browser smoke ran: 13 of 13 journeys and 42 of 42 checks. Nothing has restarted since.

    Note for production: its values live in devops.application.compass. If they override `importControls.resources`, the override needs raising too, or the next production release's import will fail the same way.
assignee: steve
label:
- bug
priority: urgent
task_status: review
---
**Independent** (chart only). Found 2 Dec 00:23 deploying sprint 136 to staging (12cfc722e, run 46777675497).

## What happened
The migrations ran and the new app pods came up, but the post-upgrade **seed import** job (`compass-import`) was OOMKilled twice, both times while "seeding the control crosswalk", after the control library, rubrics, threats and 12 frameworks had seeded. Helm marked the upgrade failed, so the deploy read red and the Browser smoke never ran. Nothing in the sprint touched the import: the job is capped at **256Mi** (chart `importControls.resources`), and it has grown with the app and the crosswalk (COM-1671 and the completeness reviews added about 2,300 links) until it no longer fits. The last deploy (66d05ff98) only just fitted.

Production uses the same chart default, so its next release would fail the same way unless its own values override it.

## What changes
- `importControls.resources` goes to 256Mi requested / 512Mi limit in the chart's defaults, which production and staging both get.
- The import's memory is checked after the next staging deploy, as for Beat and the API (memory note staging-overlay-pins-resources).
- Follow-up if it keeps growing: seed the crosswalk in batches rather than holding it all at once.

**Done when:** the staging deploy of sprint 136 goes green with the seed import completing, and the Browser smoke runs.