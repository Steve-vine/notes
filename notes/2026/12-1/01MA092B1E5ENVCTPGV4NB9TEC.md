---
id: 01MA092B1E5ENVCTPGV4NB9TEC
created: 2026-12-16T20:35:27.406731Z
updated: 2026-12-16T20:35:29.835383Z
type: task
title: One set of fix-by targets, on Admin ▸ Rubrics, for vulnerabilities, server patches and device patches, with the clock starting only when a fix exists
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2586
sprint: szastez
assignee: steve
label:
- improvement
priority: high
task_status: todo
---
Asked for by Steve, 16 Dec 2026, while testing the asset Patching tab. **Replaces COM-2585** (cancelled), which only moved the server patching days.

## What's wrong
Three settings decide how fast a security fix must land, and each works differently:

| Setting | Where | Applies to | Production today |
|---|---|---|---|
| Vulnerability fix-by targets | Admin ▸ Rubrics | every company | Critical 15 · High 30 · Medium 90 · Low 180 · Informational none, counted from first seen |
| Device patching | Inventory ▸ Settings | every company | Critical, High and Medium counted · fails after 14 days |
| Server patching | Admin ▸ Integrations ▸ Server agent, company card | one company | security fixes 14 days, known-exploited 7, otherwise an update every N days, counted from release |

So the same flaw gets different deadlines depending on how it's seen. A High fix on an AWS server is due in 14 days as a missing patch but in 30 as a vulnerability. Only servers set a shorter deadline for known-exploited flaws. Only devices can leave out low severities. Only servers are set per company.

Also, **a vulnerability's clock runs even when there is nothing to install.** Example: VUL-47233, `less` on 7 Twingate connectors. AWS says the fix is "pending" (Ubuntu hasn't released it), yet it will be overdue on 13 Jan anyway. Some flaws will never get a fix (the vendor won't fix it, or the software is out of support). AWS says so, but Compass discards that.

## What people see after the fix
**Admin ▸ Rubrics ▸ Fix-by targets** (renamed from "Vulnerability fix-by targets"). This is the one place, for every company:
- **Days to fix for each severity**: Critical, High, Medium, Low, Informational. A blank means no target, so that severity is never overdue and never fails a check.
- **Known exploited** (new row): days to fix anything on the known-exploited list, whatever its severity. The shorter of this and its severity's target applies.
- **Where a server's missing fixes can't be told exactly**: expect an update every … days (moved from the Server agent card, same wording).
- Each row's **Open now** count, and the existing "saving moves N dates / makes M overdue" preview, now count missing patches on servers and devices as well as vulnerabilities.

**It's used everywhere a fix has a deadline:**
- **Vulnerabilities:** each one's fix-by date.
- **Servers** (the asset Patching tab, the Behind / Up to date line, the server patching check): a missing fix is overdue once past its target.
- **Devices** (Inventory ▸ Devices patch status, "Workstations are patched" CHB-41): a missing patch counts once past its target. Whether a patch counts is now decided by its severity's target (blank = not counted) instead of the tick list. A patch with **no severity** follows the Informational row.

**When the clock starts:** it starts at the later of when Compass first saw it on that machine and when a fix became available.
- A missing patch or software flaw with a fix released: the later of first seen and the fix's release date.
- A setting to change, an exposed secret, a code weakness or a pen-test finding: when it was first seen, because the fix is always "available".
- **No fix yet:** the item reads **Waiting for a fix**, with no fix-by date, and isn't overdue. It still shows in every list and count, with its own figure and filter, so it can't hide. When a source later reports a fix, the clock starts from that day.
- **No fix will come** (the vendor won't fix it, or the software is out of support): this also reads **Waiting for a fix**, noting that none is expected.
- **Still no fix after its target:** once an item has been waiting longer than its severity's target (or the known-exploited one), it's flagged **"No fix after N days — needs a decision"** and goes on its owner's Actions queue. The owner accepts it with a review date, or records a mitigation (e.g. "wget removed from the image" or "port closed"), using the existing Accept route. A known-exploited flaw with no fix is flagged as soon as it's first seen.

**Compass records whether a fix exists, from every source that says so.** This means yes, no, or pending, with the fixed version where given. It is shown on the vulnerability ("Fix available: 1.25.0-2ubuntu4.5" / "Fix pending from Ubuntu" / "No fix expected"). A source that doesn't say is treated as "fix available", which is today's behaviour.

**The old settings go:**
- Inventory ▸ Settings ▸ Device patching loses the severity ticks and the days. "Old information" stays. A line points to Admin ▸ Rubrics ▸ Fix-by targets.
- The Server agent company card loses its three days fields, and gets the same pointer.
- The Patching tab (and COM-2584's Overdue view) and the Devices patch column say "Due within N days (M if known exploited) · Fix-by targets", linked for people who may change it.

**On release:** the rubric keeps its current values, and Known exploited takes 7 (the server agent's). Servers and devices then move to the rubric's days: a High server fix goes from 14 to 30 days, and a Medium device patch from 14 to 90. The release notes say how many items change state. Steve may want to set the values first, so preview them on staging.

## Done when
- [ ] Admin ▸ Rubrics ▸ Fix-by targets holds a row per severity, Known exploited, and the server update fallback. Its preview counts vulnerabilities, server fixes and device patches.
- [ ] A vulnerability's fix-by date, a server's missing fix and a device's missing patch with the same severity and start date share one due date.
- [ ] A known-exploited item takes the shorter deadline wherever it appears.
- [ ] A fix reported "pending" or "no fix" reads Waiting for a fix and isn't overdue. When the fix appears, the clock starts that day.
- [ ] An item waiting longer than its target (a known-exploited one: at once) is flagged for a decision on its owner's Actions queue. Accepting it or recording a mitigation clears the flag.
- [ ] Figures, the Security Dashboard and Vulnerabilities show Waiting for a fix as its own number and filter.
- [ ] VUL-47233 (`less`, fix pending) on production reads Waiting for a fix after the next AWS read.
- [ ] Device patching and the Server agent card no longer hold days. Each points to the rubric.
- [ ] Polaris's tools read the rubric (device settings, vulnerabilities, the server agent) and say where it is set.
- [ ] An ADR records this (it amends ADR 0129 §2).

## Notes
- **On the chain:** the settings move (server agent `fix_days` / `exploited_fix_days` / `update_days`, inventory settings `device_patch_severities` / `device_patch_days`) into the fix-target rubric (`VulnerabilityFixTarget`, plus a known-exploited row and the update fallback). Vulnerabilities gain fix availability and a "waiting since" date, missing-fix records gain a release/available date where they lack one, and the API changes shape.
- **Fix availability per source.**
  - AWS Inspector: `fixAvailable` (YES/NO/PARTIAL) and `fixedInVersion` ("NotAvailable", or a version marked "(pending)"). Today `core/vulnerabilities/clouds/aws.py` uses it only for the advice text.
  - Version match: it knows the fixed version. Check how it marks a distribution's "deferred / won't fix".
  - Collection feeds: through the feed's configuration only (ADR 0147 §9): a general "fix available" field a definition can fill. No per-service code.
  - Azure / Nessus: read what they give, or default to available.
- **Clock for server fixes today:** counted from release (`core/checks/servers.py`, `configuration.Server`). Moving to "later of first seen and release" is a change. Steve agreed the principle (16 Dec). Check where the device clock starts today.
- **Accept route:** reuse vulnerabilities' accept, with a review date and the self-accept review. For device and server patches, the decision is on the vulnerability where one exists. Otherwise it's shown on the Patching tab line. Keep it minimal.
- Code: `admin/VulnerabilityFixTargetsRubricSection.tsx`, `core/vulnerabilities/__init__.py` (`fix_targets`, `fix_by`, `preview_target`), `inventory/DevicePatchingCard.tsx`, `integrations/ServerAgentCompanyCard.tsx` (`PatchDays`), `core/checks/servers.py`, the workstation patch check, `inventory/PatchLevelCard.tsx`, `inventory/PatchingTab.tsx`, `core/vulnerabilities/figures.py`.
- Fits with **COM-2584** (Patching tab rework). If 2584 goes first, its Overdue view reads its days from here once this lands.
