---
id: 01M8HQVJ3F5CH4BRDGGCV3BCW7
created: 2026-11-28T18:49:35.599127Z
updated: 2026-11-28T19:41:37.952883Z
type: task
title: A Linux fix's "released" date is when the distribution published the fix, not when the CVE was first published, so the 14-day clock starts when there's something to install
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2247
sprint: s51yxk5
comments:
- id: 01M8HTTS8N995ZGAXX9DZ126BH
  author: Steve Vine
  at: 2026-11-28T19:41:35.89329Z
  text: |-
    Done: PR #2255, merged and on staging 11ad0bf4c (19:38).

    Checked on staging (missing-fixes read, as your account through the connector):
    - **Ubuntu:**
      - CVE-2026-84243 (glibc) now reads released 12 Nov (USN-9065-1), not 30 Oct;
      - the oldest libxml2 fix (…ubuntu3.6, CVE-2025-7425) reads 30 Oct 2025, not April 2024.
      - srv-rig-ubuntu is still Behind, rightly: most libxml2 fixes have been out for months.
    - **Rocky:** every fix now carries its advisory's date. For all three advisories (RLSA-2026:100686 curl, 100679 expat, 100487 vim), OSV's own record says Rocky published them on 21 Nov at 06:05. So srv-rig-rocky reads "Missing 19 security fixes, none yet past the company's days" (Up to date) until 5 Dec, when the 14 days run out.

    In CI:
    - a fix shipped by a notice 5 days ago, under a CVE published 40 days ago, reads 5 days;
    - a fix with only the distribution's own CVE page reads the CVE's date.

    Worth knowing: Rocky publishes its errata in batches, so several advisories can share one time. Compass takes the distribution's date as given.
assignee: steve
label:
- bug
priority: high
task_status: review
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