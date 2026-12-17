---
id: 01MA092B1E5ENVCTPGV4NB9TEC
created: 2026-12-16T20:35:27.406731Z
updated: 2026-12-17T03:01:17.218445Z
type: task
title: One set of fix-by targets, on Admin ▸ Rubrics, for vulnerabilities, server patches and device patches, with the clock starting only when a fix exists
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2586
sprint: szastez
comments:
- id: 01MA0QA36DCRQD8ASVE5HBE2PN
  author: Steve Vine
  at: 2026-12-17T00:44:21.581643Z
  text: |-
    Done — merged to main in PR #2574 (0030d4644). Not on staging yet; it goes with the rest of the sprint.

    What changes:
    - Admin ▸ Rubrics ▸ Fix-by targets is the one place for every deadline, in this fixed order: Critical known-exploited on an internet-facing system 2 days, Critical 7, High 14, Medium 30, Low 90, Informational (and no severity) none, and "expect a server update every" 35 (never blank). Release sets the policy's numbers, with no grace period.
    - Saving a row first shows what moves and what becomes overdue, by severity, separately for vulnerabilities, server fixes and device patches.
    - A vulnerability, a server's missing fix and a device's missing patch with the same severity and start share one due date. The clock starts at the later of first seen and a fix becoming available.
    - Waiting for a fix: where AWS (Inspector / Security Hub), a version match or a Collection feed says a fix is pending or never coming, the vulnerability has no fix-by date and isn't overdue.
      - It has its own Register filter ("Waiting for a fix only"), a tile on Vulnerabilities ▸ Overview and a figure on the Security Dashboard.
      - Its page says "Fix available: 1.2.3", "Fix pending since …" or "No fix expected since …".
      - When a fix appears, the clock starts that day.
      - Once it has waited past its target (an exploited internet-facing Critical: at once), its owner gets "Decide: no fix yet" on Actions. Accepting it clears that.
    - Internet-facing on each technology asset (Yes / No / Not known, and where it came from) shows on the asset's Hosting / Resilience card. The edit window sets it ("As discovery finds" / Yes / No); otherwise it comes from discovery's public addresses and internet-facing load balancers and the like. Not known counts as no, and the asset says "An exploited Critical gets 7 days, not 2".
    - The server agent's company card and Inventory ▸ Settings ▸ Device patching no longer hold days. Each says what applies and links to the rubric. The patch level says "past their fix-by targets".
    - Polaris reads the rubric (in the same order), Waiting for a fix and an asset's Internet-facing, can set Internet-facing, and says where each is set.
    - ADR 0196 records this (it amends ADR 0129 §2).

    Two decisions to know:
    - A fix with no severity has no target (the Informational row), so it is never late. On production today that's 4 of the 1,447 missing server fixes.
    - A device source that only counts critical and high together still answers by that count, as today. Otherwise many devices would have read Not known on release.

    Before release I'll give you the per-severity count of vulnerabilities that would become overdue, from the preview, and ask.
- id: 01MA0Z4T92CSM31PZPW1DG8Y3E
  author: Steve Vine
  at: 2026-12-17T03:01:17.218204Z
  text: |-
    Pre-UAT (staging fffb4e7a8, 17 Dec, E2E Test Company, E2E Admin A): **Passed, with one fix-forward (COM-2591)**.

    - **Admin ▸ Rubrics ▸ Fix-by targets:** the rows are in the agreed order with the policy's numbers: Critical known-exploited internet-facing 2, Critical 7, High 14, Medium 30, Low 90, Informational blank, server update every 35. There are no sort headers. ✔
    - **Preview:** changing High to 10 showed "4585 open vulnerabilities move; 76 become overdue (76 High)", "658 servers' missing fixes move; 9 become overdue (9 High)" and "78 devices' missing patches move". I cancelled, so it's still 14. ✔
    - **One clock:** AST-71's exact Windows fixes released 8 Dec are due 15 Dec (7 days for Critical), and srv-rig-rocky's Rocky Critical released 21 Nov was due 28 Nov. No grace period. ✔
    - **Vulnerabilities ▸ Overview:** the "Waiting for a fix 0 · No fix available yet: never overdue" tile opens the Register with waiting_for_fix=1. E2E has no source reporting a pending fix, so it's 0. ✔
    - **Edit window:** Internet-facing "As discovery finds / Yes / No", described "Discovery found: Not known". ✔
    - **Failed:** the asset page itself doesn't show Internet-facing. It's only on the owner portal's card. **COM-2591** fixes forward (Overview ▸ Hosting and access), PR #2581.
    - **Couldn't check:**
      - VUL-47233 (`less`, fix pending) reading Waiting for a fix needs production's next AWS read after release.
      - The "Decide: no fix yet" action needs an item waiting past its target, and E2E has none.

    Screenshots: ~/compass-uat/sprint-141/COM-2586/
assignee: steve
label:
- improvement
priority: high
task_status: review
---
Asked for by Steve, 16 Dec 2026, while testing the asset Patching tab. **Replaces COM-2585** (cancelled), which only moved the server patching days.

## What's wrong
Three settings decide how fast a security fix must land, and each works differently:

| Setting | Where | Applies to | Production today |
|---|---|---|---|
| Vulnerability fix-by targets | Admin ▸ Rubrics | every company | Critical 15 · High 30 · Medium 90 · Low 180 · Informational none, counted from first seen (installed defaults) |
| Device patching | Inventory ▸ Settings | every company | Critical, High and Medium counted · fails after 14 days |
| Server patching | Admin ▸ Integrations ▸ Server agent, company card | one company | security fixes 14 days, known-exploited 7, otherwise an update every 35 days, counted from release |

**None of them matches the company's policy.** The vulnerability management policy says:

| Severity | Fix within | Typically |
|---|---|---|
| Critical | 7 days; 48 hours if it is being actively exploited and the system is internet-facing | Remotely exploitable without credentials, or actively exploited |
| High | 14 days | Exploitable with some access, or exposing information classified Confidential or Restricted |
| Medium | 30 days | Harder to exploit, or limited impact |
| Low | 90 days | Minimal impact |

So the same flaw gets different deadlines depending on how it's seen. A High fix on an AWS server is due in 14 days as a missing patch but in 30 as a vulnerability, and the policy says 14. Only servers set a shorter deadline for known-exploited flaws, and they do it for any severity, which the policy doesn't. Only devices can leave out low severities. Only servers are set per company.

Also, **a vulnerability's clock runs even when there is nothing to install.** Example: VUL-47233, `less` on 7 Twingate connectors. AWS says the fix is "pending" (Ubuntu hasn't released it), yet it will be overdue anyway. Some flaws will never get a fix (the vendor won't fix it, or the software is out of support). AWS says so, but Compass discards that.

## What people see after the fix
**Admin ▸ Rubrics ▸ Fix-by targets** (renamed from "Vulnerability fix-by targets"). This is the one place, for every company, set on release to the policy's numbers. **The rows appear in exactly this order** (Steve, 16 Dec):

| # | Row | Target |
|---|---|---|
| 1 | Critical, known exploited, on an internet-facing system (new) | **2 days** (the policy's 48 hours) |
| 2 | Critical | **7 days** |
| 3 | High | **14 days** |
| 4 | Medium | **30 days** |
| 5 | Low | **90 days** |
| 6 | Informational (and patches with no severity) | **none**: not counted, never overdue |
| 7 | Where a server's missing fixes can't be told exactly: expect an update every | **35 days** (moved from the Server agent card, same wording) |

- This order is fixed: most urgent first. The table's sort headers go, or default to this order and return to it.
- **There is no "known exploited, any severity" row** (Steve, 16 Dec). It is too blunt: a Low on an isolated internal system would get 7 days. Apart from the 2-day Critical row, a known-exploited flaw follows its own severity's target. Its known-exploited mark still shows, and can still be filtered and sorted on, as today.
- The server agent's "known-exploited fixes within 7 days" setting goes and isn't carried over.
- Each target is editable, and a blank means no target.
- Each row's **Open now** count, and the existing "saving moves N dates / makes M overdue" preview, now count missing patches on servers and devices as well as vulnerabilities.
- The section's note quotes the policy's "Typically" column for each severity. Compass doesn't re-grade severities, so it's guidance only.

**Internet-facing: a new answer on each technology asset** (Yes / No / Not known), shown on Overview with where it came from:
- **From the cloud, automatically:** Yes if any of the asset's live machines or resources has a public address, or is an internet-facing load balancer, container app or similar. Discovery already records these per resource.
- **Entered by a person**, for on-premises systems or to correct the cloud (e.g. a server reached only through a firewall rule). What's entered wins, and the cloud's differing value shows beside it, as with other Specification values.
- **Not known** is treated as not internet-facing for the deadline, and the asset says so ("Internet-facing not known — an exploited Critical gets 7 days, not 2").

**It's used everywhere a fix has a deadline:**
- **Vulnerabilities:** each one's fix-by date.
- **Servers** (the asset Patching tab, the Behind / Up to date line, the server patching check): a missing fix is overdue once past its target.
- **Devices** (Inventory ▸ Devices patch status, "Workstations are patched" CHB-41): a missing patch counts once past its target. Whether a patch counts is now decided by its severity's target (blank = not counted) instead of the tick list. A patch with **no severity** follows the Informational row. Devices are treated as not internet-facing.

**When the clock starts:** it starts at the later of when Compass first saw it on that machine and when a fix became available.
- A missing patch or software flaw with a fix released: the later of first seen and the fix's release date.
- A setting to change, an exposed secret, a code weakness or a pen-test finding: when it was first seen, because the fix is always "available".
- **No fix yet:** the item reads **Waiting for a fix**, with no fix-by date, and isn't overdue. It still shows in every list and count, with its own figure and filter, so it can't hide. When a source later reports a fix, the clock starts from that day.
- **No fix will come** (the vendor won't fix it, or the software is out of support): this also reads **Waiting for a fix**, noting that none is expected.
- **Still no fix after its target:** once an item has been waiting longer than its target, it's flagged **"No fix after N days — needs a decision"** and goes on its owner's Actions queue. The owner accepts it with a review date, or records a mitigation (e.g. "wget removed from the image" or "port closed"), using the existing Accept route. An exploited Critical on an internet-facing system with no fix is flagged as soon as it's first seen.
- **A Critical added to the known-exploited list later, or an asset becoming internet-facing,** moves its exploited Criticals to 2 days from that day (they aren't overdue retrospectively).

**Compass records whether a fix exists, from every source that says so.** This means yes, no, or pending, with the fixed version where given. It is shown on the vulnerability ("Fix available: 1.25.0-2ubuntu4.5" / "Fix pending from Ubuntu" / "No fix expected"). A source that doesn't say is treated as "fix available", which is today's behaviour.

**The old settings go:**
- Inventory ▸ Settings ▸ Device patching loses the severity ticks and the days. "Old information" stays. A line points to Admin ▸ Rubrics ▸ Fix-by targets.
- The Server agent company card loses its three days fields, and gets the same pointer.
- The Patching tab (and COM-2584's Overdue view) and the Devices patch column say "Due within N days · Fix-by targets", linked for people who may change it.

**On release:** the rubric is set to the policy's numbers above. This tightens vulnerabilities a lot (Critical 15→7, High 30→14, Medium 90→30, Low 180→90), so **many open vulnerabilities will become overdue on the day.** The release notes give the count per severity, taken from the preview on staging and production. On release, items already open keep their first-seen date: the targets apply from first seen, so no grace period. Steve may choose a grace period instead; ask before release.

## Done when
- [ ] Admin ▸ Rubrics ▸ Fix-by targets lists, in this order: Critical-exploited-internet-facing 2, Critical 7, High 14, Medium 30, Low 90, Informational none, server update fallback 35, each editable. There is no any-severity known-exploited row. Its preview counts vulnerabilities, server fixes and device patches.
- [ ] A vulnerability's fix-by date, a server's missing fix and a device's missing patch with the same severity and start date share one due date.
- [ ] A known-exploited Critical on an internet-facing asset takes 2 days wherever it appears. Any other known-exploited flaw follows its own severity, e.g. a known-exploited Low on an internal system gets 90 days.
- [ ] Every technology asset shows Internet-facing (Yes / No / Not known) and where it came from. The cloud fills it, and a person can set or correct it.
- [ ] A fix reported "pending" or "no fix" reads Waiting for a fix and isn't overdue. When the fix appears, the clock starts that day.
- [ ] An item waiting longer than its target (an exploited internet-facing Critical: at once) is flagged for a decision on its owner's Actions queue. Accepting it or recording a mitigation clears the flag.
- [ ] Figures, the Security Dashboard and Vulnerabilities show Waiting for a fix as its own number and filter.
- [ ] VUL-47233 (`less`, fix pending) on production reads Waiting for a fix after the next AWS read.
- [ ] Device patching and the Server agent card no longer hold days. Each points to the rubric.
- [ ] Polaris's tools read the rubric (device settings, vulnerabilities, the server agent) and the asset's Internet-facing, and say where each is set. They list the rubric in the same order.
- [ ] An ADR records this (it amends ADR 0129 §2).

## Notes
- **On the chain:**
  - The settings move (server agent `fix_days` / `update_days`; `exploited_fix_days` is dropped; inventory settings `device_patch_severities` / `device_patch_days`) into the fix-target rubric (`VulnerabilityFixTarget`, plus the Critical-exploited-internet-facing row and the update fallback).
  - The technology asset gains Internet-facing (entered value plus derived).
  - Vulnerabilities gain fix availability and a "waiting since" date.
  - Missing-fix records gain a release/available date where they lack one.
  - The API changes shape.
- **Row order:** the rubric section currently uses `SortableTh` with `SEVERITY_ORDER`. Make the order fixed (most urgent first), with the new row first; the screen-conventions test accepts a table marked as not sortable.
- **Internet-facing from discovery:** EC2 / Azure VM "Has a public address", ELB `internet_facing` (`core/discovery/aws/elb.py`), Azure container apps `internet_facing` (`azure/container_apps.py`), the Azure firewall rules, and similar. Derive it generally from those facts, not per service in Collection code (ADR 0147 §9 applies to Collection feeds).
- **Fix availability per source.**
  - AWS Inspector: `fixAvailable` (YES/NO/PARTIAL) and `fixedInVersion` ("NotAvailable", or a version marked "(pending)"). Today `core/vulnerabilities/clouds/aws.py` uses it only for the advice text.
  - Version match: it knows the fixed version. Check how it marks a distribution's "deferred / won't fix".
  - Collection feeds: through the feed's configuration only (ADR 0147 §9): a general "fix available" field a definition can fill. No per-service code.
  - Azure / Nessus: read what they give, or default to available.
- **Clock for server fixes today:** counted from release (`core/checks/servers.py`, `configuration.Server`). Moving to "later of first seen and release" is a change. Steve agreed the principle (16 Dec). Check where the device clock starts today.
- **Accept route:** reuse vulnerabilities' accept, with a review date and the self-accept review. For device and server patches, the decision is on the vulnerability where one exists. Otherwise it's shown on the Patching tab line. Keep it minimal.
- **Policy source:** the company's vulnerability management policy (the severity table Steve pasted, 16 Dec). The policy's "Typically" wording (e.g. "exposing information classified Confidential or Restricted" for High) is guidance shown on the rubric. Compass doesn't re-grade severities automatically.
- Code: `admin/VulnerabilityFixTargetsRubricSection.tsx`, `core/vulnerabilities/__init__.py` (`fix_targets`, `fix_by`, `preview_target`), `inventory/DevicePatchingCard.tsx`, `integrations/ServerAgentCompanyCard.tsx` (`PatchDays`), `core/checks/servers.py`, the workstation patch check, `inventory/PatchLevelCard.tsx`, `inventory/PatchingTab.tsx`, `core/vulnerabilities/figures.py`, `inventory/Specification.tsx` (Internet-facing).
- Fits with **COM-2584** (Patching tab rework). If 2584 goes first, its Overdue view reads its days from here once this lands.
