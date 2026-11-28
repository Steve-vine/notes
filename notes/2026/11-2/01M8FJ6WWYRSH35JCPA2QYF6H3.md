---
id: 01M8FJ6WWYRSH35JCPA2QYF6H3
created: 2026-11-27T22:32:26.782728Z
updated: 2026-11-28T18:48:04.653639Z
type: task
title: 'The Security Feed checks each server''s own version: "Everything we run" compares the exact version discovered on every server, and a match names each server with its version'
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2212
sprint: s51yxk5
blocked_by:
- 01M8FJ6FP65A48HF2SCP8MPF4K
- 01M8FATKBRPVSNTVEM5E7C89ZT
comments:
- id: 01M8GF2E1X8JJ4GTTXTHJQQW1R
  author: Steve Vine
  at: 2026-11-28T06:56:49.213008Z
  text: |-
    Built: PR #2224, merged to main (not on staging yet; it goes with the sprints' deploy).

    What's there:
    - On a Security Feed item that matches "Everything we run", each system shows its own server's version and verdict: "AST-1 SRV01 — 129.0.6668.59 (affected; fixed in 130.0.6723.58)". The version comes from what discovery found on that server, agent or cloud.
    - A server that reports no version uses the register's, marked "version from the Software register".
    - Servers checked and not affected are listed last, greyed, so it's clear they were looked at.
    - A server that discovery found running the software is named too, even if the register entry doesn't list it.
    - If every server is on a fixed version, there's no match, whatever the register says.
    - Raise offers only the affected servers.
    - The Products tab shows "12 servers · 4 versions" under each entry's systems, and says matching uses each server's own version.
    - When a read changes a version that a register entry claims, the company's matches are worked out again. One rematch is queued per company, held for five minutes.

    One deliberate exception: a distribution's own Linux package (Ubuntu's PHP, say) isn't compared with NVD's ranges. Its version carries the distribution's backported fixes, so it would read affected for ever. It keeps the register's version until Linux exact matching (COM-2215) judges it by the distribution's own data.

    Matches are still "possibly affects us" until a person confirms them.

    For you to look at: on staging, a feed item for software the test servers report at two versions, once they're running.
- id: 01M8HQRS9D9XNZFF8REHQ8M9EB
  author: Steve Vine
  at: 2026-11-28T18:48:04.653392Z
  text: |-
    Pre-UAT (28 Nov, staging, as E2E Admin A): **Passed**.

    - The feed item CVE-2026-84243 (glibc) matches the E2E Test Company's "Everything we run" list. It reads "Affects us: exact match — a server's build is missing the fix". Under Systems it names "AST-69 srv-rig-ubuntu — glibc 2.39-0ubuntu8.9 (affected; fixed in 2.39-0ubuntu8.12)": the server's own installed version, not one version for the product.
    - With libxml2 upgraded on one server, the libxml2 items moved to fixed for that server alone, and back when it was held back again.

    Screenshot: ~/compass-uat/131/COM-2212/.

    Couldn't check: two servers with different versions of one Windows program, since staging has no Windows servers. CI covers it.
assignee: steve
label:
- feature
priority: high
task_status: review
---
**On the chain** (API). ADR 0188 (COM-2211). First build task of the sprint.

## What people see
- On a Security Feed item that matches, **the systems it names show each server's own version**: "SRV01 — Google Chrome 129.0.6668.59 (affected; fixed in 130.0.6723.58) · SRV07 — 130.0.6723.70 (not affected)". Today it shows the one version on the Software register entry.
- A server that reports **no exact version** for that software falls back to the register's version, marked "version from the Software register".
- The **Products** tab shows, per linked product, how many servers run it and the spread of versions ("12 servers · 4 versions").
- **Not affected** servers are listed under the match but greyed, so it's clear they were checked.
- This works for every source of discovered software: the agent (ADR 0187), AWS, Azure and Google Cloud.
- Nothing else changes: these matches are still **possibly affects us** until a person confirms them (ADR 0139 §8); exact matches arrive in later tasks.

## Notes (technical)
- `core/security_feed/matching.py company_context()` today compares `SoftwareProductLink.version` for the `SoftwareAsset`, reaching systems through `ContainerSoftware`. Add the per-resource path: `SoftwareAsset.discovery_key` → `DiscoveredSoftware` rows with that key on resources under each container (`TechnologyAssetResource`) → compare each row's `version` with `core/security_feed/versions.py`. Use the register version only where no resource row has a version.
- Return per-container results (affected / not affected / can't compare / versions not stated) with the version used and where it came from.
- Watch performance: a company may have thousands of rows; batch per product, not per item.
- `raising.py raise_vulnerabilities()` raises only on the affected servers.

**Done when:** on staging, a feed item for software the test rig reports at two versions names both servers with their versions, one affected and one not; and a confirmed raise creates issues only on the affected server.