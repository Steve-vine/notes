---
id: 01MA9F03ZEA17112CJZA6Z9XNB
created: 2026-12-20T10:12:15.982638Z
updated: 2026-12-20T11:32:51.767792Z
type: task
title: A server that a patch feed reads and finds nothing missing has its old missing-patch vulnerabilities closed, instead of left open forever
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2647
sprint: szastez
assignee: steve
label:
- bug
priority: high
task_status: active
---
Found on production, 20 Dec 2026, checking the Automox feed run after adding Fixed by (COM-2641).

## What's wrong
The Automox feed "Missing critical and high patches (Windows Servers group)" closes a vulnerability when Automox stops reporting it, but only on servers that still have *something* missing. Once a server has nothing missing, the read lists nothing for it, and its old records are left open for good.

Today's run (10:05) reported **39 "not in run"**: open records the feed no longer sees and never closes. Example: VUL-37114, KB5139772 on MPTestDB. Automox last saw it on 9 Dec, Azure says it's installed (its copy is Fixed), and it still reads **open, critical, known exploited, overdue**. The same goes for KB5139772 on MPWXDataDB1, MPWXWebConn, ELM, Saber2, mpwxautomate, mpwxaadc and MPWXUniPrint. Open and overdue counts, compliance checks and the security dashboard all overstate what's outstanding.

**Why (technical):** the feed closes by "missing" with a scope, so in `core/feeds/vulnerabilities.py` `apply()` → `_within_scope` / `sources.ingest`, "a target the run didn't list is left as it was" (ADR 0148: close only where it looked). A target counts as "listed" only when a record names it. The run *did* look at the server: the follow-on read `/servers/{id}/packages` was made and came back empty after `choose`. That isn't recorded, so the server reads as not looked at.

## What people see after the fix
- A server the run read whose list came back empty counts as looked at. Its open records from that feed close as fixed, with "No longer reported by Automox · Missing critical and high patches" in the timeline, as any record that stops being seen does.
- A server the run could **not** read (403 skipped, read failed, `max_follow` reached, or a group not chosen) is still left as it was. Nothing is closed for a server Compass didn't see.
- It works for any feed whose follow-on reads list per target: general, never Automox-specific (ADR 0147 §9). For example, the run records each parent item a follow-on read was made for, and the parent's target, through the same mapping (the target is `device.name`, the parent the follow-on read is made for).

## Done when
- [ ] On production after release, the next run of the Automox patches feed closes VUL-37114 (MPTestDB) and the other KB5139772 records on the seven servers above, and its "not in run" count drops from 39 to only the servers it couldn't read.
- [ ] A test: a server with two missing patches, then a run where its package list is empty, closes both. A run where its package read is forbidden (skipped) closes nothing.
- [ ] A server that leaves the Windows Servers group (no longer read) keeps its records as they were.
- [ ] Preview says how many it would close this way.

## Notes
- Likely general to every feed with per-target follow-on reads (Automox, Nessus by scan host, Defender per machine). Check them on production after release.
- Independent unless the fix needs the feed definition to say which field names the target on a parent (a configuration-language addition; then update ADR 0148 §closing).
- **Don't start yet**: log-only session; Steve gives the word to build.