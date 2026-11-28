---
id: 01M8HQVJ3F5CH4BRDGGCV3BCW7
created: 2026-11-28T18:49:35.599127Z
updated: 2026-11-28T18:54:43.183994Z
type: task
title: A Linux fix's "released" date is when the distribution published the fix, not when the CVE was first published, so the 14-day clock starts when there's something to install
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2247
sprint: s51yxk5
assignee: steve
label:
- bug
priority: high
task_status: active
---
**Independent** (no migration or API change). Found in the pre-UAT pass (28 Nov). Fix forward for COM-2215 / COM-2217 (ADR 0188 call 5: "due within 14 days of release").

## What went wrong
On staging, srv-rig-ubuntu's Patch level says "the oldest was released 963 days ago (libxml2 2.9.14+dfsg-1.3ubuntu3.6)", and every one of its 33 missing fixes is past the company's 14 days. The date shown, and the clock that judges Behind and overdue, is the **CVE's** publication date, not when Ubuntu published the fixed package. A CVE published in March whose fix Ubuntu ships in November reads as eight months overdue the day the fix appears.

Example: CVE-2026-84243 (glibc) was published 30 Oct; Ubuntu's fix came with USN-9065-1 on 12 Nov. Compass says "released 30 Oct".

## What people see after the fix
- A Linux missing fix's "released" date is the date of the distribution's advisory that ships it (USN, DSA, RHSA, RLSA, ALSA…). Where a distribution only has its CVE tracker page for it (Ubuntu's or Debian's own CVE record, with no announcement), the CVE's date stays.
- Behind, overdue counts, the oldest-missing line, CHB-24 and Polaris's "days available" all follow that date.
- Windows is unchanged (Microsoft's release date is already the fix's).

**Done when:** in CI, a fix shipped by an advisory dated after the CVE is dated by the advisory, and one with only a tracker record by the CVE; on staging CVE-2026-84243 reads released 12 Nov on srv-rig-ubuntu.