---
id: 01MAMBXNHMJ6DX17FKFEQPS7HS
created: 2026-12-24T15:50:08.692767Z
updated: 2026-12-24T15:50:11.75949Z
type: task
title: Vulnerabilities stranded on the duplicate image assets are counted twice
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2713
sprint: shmmcvn
assignee: steve
priority: high
task_status: active
---
Found checking production after v0.57.0 (24 Dec): COM-2711's tidy left all 61 duplicate container images in place (chinwag/builder is still AST-266 and AST-327), because each empty copy still holds vulnerabilities.

**What happened:** the first save of the images rule raised each image's findings on the first copy (AST-266). The late second save made a second copy (AST-327), moved the targets onto it and raised the same findings again there. The first copy's vulnerabilities kept no target: open, fed by nothing, never closing. The Overview's systems list shows both copies with the same counts (26 critical, 102 high for chinwag/builder), so about 6,000 open findings are counted twice. COM-2711's lock stops this happening again; this is the clean-up of what it left.

**Done when:**
- On each such copy (an asset an asset rule makes, created since 21 Dec, with no target or source, whose same-named twin of the same kind holds the targets), a vulnerability whose issue the twin also has is marked **Logged in error**, its history saying it was a duplicate an interrupted asset-rule save left on the copy, with the twin's reference. Nothing on the twin changes.
- The copy is then removed, as COM-2711's tidy would have done, if nothing else is attached to it. A copy holding anything else, or a vulnerability the twin doesn't have, is left alone.
- No figure counts them: Overview open totals drop by the duplicates, each image appears once.
- A migration test on seeded duplicates; checked on staging (nothing there to tidy); on production only after a release Steve asks for. On the chain (migration).