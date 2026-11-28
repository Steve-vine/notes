---
id: 01M8HQJDXCCGKCYJAFRCNWM14X
created: 2026-11-28T18:44:36.396473Z
updated: 2026-11-28T18:49:44.953906Z
type: task
title: A Red Hat family server's missing fixes list each fix once, with every package it covers ("curl-minimal, libcurl-minimal → 7.76.1-44.el9_9.1")
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2246
sprint: s51yxk5
assignee: steve
label:
- improvement
priority: low
task_status: active
---
**Independent**. Found in the pre-UAT pass (28 Nov). Follows COM-2215 / COM-2217.

On staging, srv-rig-rocky's Patch level lists CVE-2026-11856 twice, once for curl-minimal and once for libcurl-minimal: Red Hat's advisories name every binary package, and both come from curl. "Missing 33 security fixes" counts those rows, so it's about double the number of distinct fixes. (Vulnerabilities are right: one per CVE per server.)

## After the fix
- The missing list has one row per CVE, naming every package it covers ("curl-minimal, libcurl-minimal 7.76.1-43.el9 → 7.76.1-44.el9_9.1 · RLSA-2026:100686").
- "Missing N security fixes" and CHB-24 count distinct fixes.

**Done when:** on staging, srv-rig-rocky's count matches its distinct CVEs and each appears once.