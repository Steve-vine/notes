---
id: 01MAMBXNHMJ6DX17FKFEQPS7HS
created: 2026-12-24T15:50:08.692767Z
updated: 2026-12-27T09:48:58.134063Z
type: task
title: Vulnerabilities stranded on the duplicate image assets are counted twice
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2713
sprint: shmmcvn
comments:
- id: 01MAMDDTWRK93EKF529VCJYV4D
  author: Steve Vine
  at: 2026-12-24T16:16:27.032317Z
  text: |-
    **Done directly on production (Steve's decision: delete), 24 Dec 16:17. No code change: COM-2711's lock already stops it recurring.**

    Read-only check first (database at 1074): 61 empty copies, all container images, created by the interrupted save, each with a same-named twin holding the targets. Nothing else was attached to them: no links of any kind.
    - On the copies: 22,610 vulnerabilities (3,068 open, 16,529 accepted, 3,013 fixed). Every one also exists on its twin.
    - All were raised automatically between 12:38 and 12:39 on 24 Dec. None was touched by a person: no comments by a person, no state set by a person, no risk/decision/register/evidence link, no acceptance request, no severity override.

    Safety copy, as CSV files ready to load straight back in: g5 `~/compass-prod-backups/com-2713-20261224T161436Z/` holds containers (61), vulnerabilities (22,610), vulnerability_sightings (22,610) and vulnerability_comments (50,946).

    One transaction, set to commit only if the counts matched exactly:
    - deleted 50,946 automatic history lines, 22,610 sightings and 22,610 vulnerabilities;
    - removed the 61 copies (deleted_at set, as the 1074 tidy does).

    Afterwards:
    - Open vulnerabilities went from 39,492 to **36,424**.
    - There are 61 live images, one of each. chinwag/builder is AST-327 only, still holding its 231 open findings.
    - Nothing remains on the removed copies.
assignee: steve
label: null
priority: high
task_status: done
---
Found checking production after v0.57.0 (24 Dec): COM-2711's tidy left all 61 duplicate container images in place (chinwag/builder is still AST-266 and AST-327), because each empty copy still holds vulnerabilities.

**What happened:** the first save of the images rule raised each image's findings on the first copy (AST-266). The late second save made a second copy (AST-327), moved the targets onto it and raised the same findings again there. The first copy's vulnerabilities kept no target: open, fed by nothing, never closing. The Overview's systems list shows both copies with the same counts (26 critical, 102 high for chinwag/builder), so about 6,000 open findings are counted twice. COM-2711's lock stops this happening again; this is the clean-up of what it left.

**Decision (Steve, 24 Dec): the duplicates are deleted**, not marked Logged in error.

**Done when:**
- On each such copy (an asset an asset rule makes, created since 21 Dec, with no target or source, whose same-named twin of the same kind holds the targets), the vulnerabilities whose issue the twin also has are deleted, and then the copy is removed, as COM-2711's tidy would have done. Nothing on the twin changes.
- A copy holding anything else, or a vulnerability the twin doesn't have, is left alone.
- No figure counts them: Overview open totals drop by the duplicates, each image appears once.
- A migration test on seeded duplicates; checked on staging (nothing there to tidy); on production only after a release Steve asks for. On the chain (migration).

**Paused 24 Dec on Steve's word**: no code until he says go.