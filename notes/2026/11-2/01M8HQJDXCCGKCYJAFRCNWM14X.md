---
id: 01M8HQJDXCCGKCYJAFRCNWM14X
created: 2026-11-28T18:44:36.396473Z
updated: 2026-11-28T19:41:38.936872Z
type: task
title: A Red Hat family server's missing fixes list each fix once, with every package it covers ("curl-minimal, libcurl-minimal → 7.76.1-44.el9_9.1")
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2246
sprint: s51yxk5
comments:
- id: 01M8HRYB68KG1HV5AYBP8CCPTN
  author: Steve Vine
  at: 2026-11-28T19:08:35.40003Z
  text: |-
    Done: PR #2254, merged to main (d0e194b77). It goes to staging with COM-2247.

    A fix that covers several binary packages is now one row naming them all: "curl-minimal, libcurl-minimal 7.76.1-43.el9 → 0:7.76.1-44.el9_9.1 · RLSA-2026:100686". Everything else follows it: the Patch level card, its "Missing N" count, CHB-24, Polaris's missing-fixes reads and the Version match vulnerability's text.

    In CI:
    - two binary packages of one fix make one row;
    - the same package named twice stays one name;
    - different installed versions stay apart.

    I'll confirm srv-rig-rocky's count on staging after the deploy.
- id: 01M8HTTW7R6KE81DA3KJQDYZMX
  author: Steve Vine
  at: 2026-11-28T19:41:38.936678Z
  text: 'Checked on staging 11ad0bf4c: srv-rig-rocky now lists 19 missing fixes, each CVE once. The curl ones read "curl-minimal, libcurl-minimal 7.76.1-43.el9 → 0:7.76.1-44.el9_9.1 · RLSA-2026:100686". CHB-24 counts 19, where it said 33 before.'
assignee: steve
label:
- improvement
priority: low
task_status: review
---
**Independent**. Found in the pre-UAT pass (28 Nov). Follows COM-2215 / COM-2217.

On staging, srv-rig-rocky's Patch level lists CVE-2026-11856 twice, once for curl-minimal and once for libcurl-minimal: Red Hat's advisories name every binary package, and both come from curl. "Missing 33 security fixes" counts those rows, so it's about double the number of distinct fixes. (Vulnerabilities are right: one per CVE per server.)

## After the fix
- The missing list has one row per CVE, naming every package it covers ("curl-minimal, libcurl-minimal 7.76.1-43.el9 → 7.76.1-44.el9_9.1 · RLSA-2026:100686").
- "Missing N security fixes" and CHB-24 count distinct fixes.

**Done when:** on staging, srv-rig-rocky's count matches its distinct CVEs and each appears once.