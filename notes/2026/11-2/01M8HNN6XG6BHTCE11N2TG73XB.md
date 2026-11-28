---
id: 01M8HNN6XG6BHTCE11N2TG73XB
created: 2026-11-28T18:11:10.384248Z
updated: 2026-11-28T18:12:38.03493Z
type: task
title: 'A Linux server''s patch level doesn''t claim "0 updates installed": the updates count is for Windows, and a Linux server says its last package change instead'
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2245
sprint: smfrbak
assignee: steve
label:
- improvement
priority: low
task_status: active
---
**Independent** (screen wording only). Found in the pre-UAT pass (28 Nov). Fix forward for COM-2206.

On staging, srv-rig-ubuntu's Patch level reads "Build 24.04.5 LTS (Noble Numbat) · last update installed 28 Nov 2026 · 0 updates installed". A Linux server has no list of installed updates (that's Windows' KB list), so "0 updates installed" reads as though it has never been patched.

## After the fix
- A Linux server's line reads "24.04.5 LTS (Noble Numbat) · last package change 28 Nov 2026", with no updates count and no "Build" prefix (the distribution's release isn't a build).
- A Windows server's line is unchanged.

**Done when:** in CI, the card's Linux and Windows lines read as above; on staging srv-rig-ubuntu's card no longer says "0 updates installed".