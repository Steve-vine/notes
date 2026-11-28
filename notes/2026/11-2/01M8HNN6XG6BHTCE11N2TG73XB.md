---
id: 01M8HNN6XG6BHTCE11N2TG73XB
created: 2026-11-28T18:11:10.384248Z
updated: 2026-11-28T18:47:41.978387Z
type: task
title: 'A Linux server''s patch level doesn''t claim "0 updates installed": the updates count is for Windows, and a Linux server says its last package change instead'
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2245
sprint: smfrbak
comments:
- id: 01M8HQR2BV6SHQ23CEX9X78YKZ
  author: Steve Vine
  at: 2026-11-28T18:47:41.179601Z
  text: |-
    Done: PR #2252, merged and on staging 193ce3633 (18:41).

    Checked on staging: srv-rig-ubuntu's Patch level now reads "24.04.5 LTS (Noble Numbat) · last package change 28 Nov 2026", with no "0 updates installed" and no "Build" prefix. Screenshot: ~/compass-uat/130/COM-2245/.

    In CI: the card's Linux line, and the Windows lines unchanged ("Build 20348.2849 · last update installed … · N updates installed").
assignee: steve
label:
- improvement
priority: low
task_status: review
---
**Independent** (screen wording only). Found in the pre-UAT pass (28 Nov). Fix forward for COM-2206.

On staging, srv-rig-ubuntu's Patch level reads "Build 24.04.5 LTS (Noble Numbat) · last update installed 28 Nov 2026 · 0 updates installed". A Linux server has no list of installed updates (that's Windows' KB list), so "0 updates installed" reads as though it has never been patched.

## After the fix
- A Linux server's line reads "24.04.5 LTS (Noble Numbat) · last package change 28 Nov 2026", with no updates count and no "Build" prefix (the distribution's release isn't a build).
- A Windows server's line is unchanged.

**Done when:** in CI, the card's Linux and Windows lines read as above; on staging srv-rig-ubuntu's card no longer says "0 updates installed".