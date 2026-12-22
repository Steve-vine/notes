---
id: 01MACFCSCX51CAH1PHQZ6QGW2X
created: 2026-12-21T14:16:54.429064Z
updated: 2026-12-22T13:33:29.767111Z
type: task
title: '[3.4] A coverage view: how much of each kind of asset is checked by a tool, how much is inferred, and what nothing covers'
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2670
sprint: shmmcvn
blocked_by:
- 01MACFD7N6SHRXD7ZV2YZFB6YB
- 01MACFCHYCVF5F8QXGTVZCDT18
comments:
- id: 01MACJXSFAMWG08YC89QQZBYRS
  author: Steve Vine
  at: 2026-12-21T15:18:37.290049Z
  text: Track 2 (software and matching), once COM-2662 and COM-2663 from Track 1 are on main. Built by the Track 2 builder started 21 Dec.
- id: 01MADCY0GBPKKXQ4DBR15YS2ZY
  author: Steve Vine
  at: 2026-12-21T22:53:07.467011Z
  text: |-
    Merged: PR #2666 (a726ade4d). No migration: the day's coverage is kept with the nightly vulnerability figures.

    What changed
    - **Vulnerabilities ▸ Overview** has a **Coverage** card, and the **Security Dashboard**'s Vulnerabilities panel has a Coverage section. Each kind of asset gets one line, for example "Workstations: 72% of findings detected, 28% inferred · 41 devices with no detecting source · 12 stale · 3 possible". The kinds are workstations (Devices), servers, cloud accounts, images and repositories.
    - **Each figure opens the list behind it.** The detected and inferred shares open the Register on that kind of asset, by Evidence. "No detecting source" and "stale" open Devices or Technology assets with the Sources filter, so the count and the list always agree.
    - **A chart** shows the share of each kind's assets that a source detects vulnerabilities on, over 90 days, so adding or removing a tool moves the needle. It starts from the first nightly figures after this release; earlier days are left out, not guessed.
    - **Not assessed**: an asset or device with nothing open and no source checking it now says "Not assessed: no source checks it for vulnerabilities, so none open doesn't mean none", not "Nothing open". This shows on its Vulnerabilities tab and card, and in a device's window.
    - The Register's **On** filter gains Servers, Cloud accounts, Images and Repositories.
    - **Polaris** answers "how much of the estate is actually scanned?" from its vulnerability figures, per kind of asset and month by month.

    Calls worth knowing
    - Servers are technology assets of kind System. Applications and datastores aren't in the view. Decommissioned assets are left out.
    - The chart plots the share of assets with a detecting source. The detected-versus-inferred split is in the lines and in Polaris's answer.
    - No staging or production change is needed. To check it on staging, look at the chart after a night has passed.
- id: 01MAEP7G49R8BYXEPC49JMX9NC
  author: Steve Vine
  at: 2026-12-22T10:54:49.993282Z
  text: |-
    Pre-UAT pass, 22 Dec (staging d8ad002dc), E2E Test Company as E2E Admin A: Failed. Two defects logged: COM-2686 and COM-2687.

    Steps and what I saw:
    - Vulnerabilities ▸ Overview has a Coverage card:
      - "Workstations: no open findings · 10 devices with no detecting source · 4 stale"
      - "Servers: 95% of findings detected, 5% inferred · 36 servers with no detecting source · 6 stale"
      - "Cloud accounts / Images / Repositories: none recorded"
    - The chart line reads "Assets with a detecting source, 90 days: How coverage moves shows here once the nightly figures have kept a day or two." The chart itself needs a night's figures, so Couldn't check that part.
    - The stale links agree: Workstations "4 stale" opens Devices with 4.
    - COM-2687: "10 devices with no detecting source" opens Devices reading "9 of 36 devices match". The tenth seems to be a second E2E-LT-09 record that is gone from every source. The servers count (36) is also more than the matching technology assets (26).
    - COM-2686: both Servers links ("36 servers with no detecting source", "6 stale") open Technology assets reading "No technology assets yet", 0 of 0. The list refuses the link's "every environment" choice.

    For Steve: the coverage chart after tonight's figures.

    Screenshots: ~/compass-uat/sprint-144/COM-2670/
- id: 01MAEZA0S79Q1JSV1E771W25S2
  author: Steve Vine
  at: 2026-12-22T13:33:29.766854Z
  text: |-
    Pre-UAT recheck, 22 Dec (staging 83a6c5677), E2E Test Company as E2E Admin A: Passed with COM-2686 and COM-2687. The coverage chart is still to come (it needs a night's figures).

    The Coverage card now reads:
    - "Workstations: no open findings · 9 devices with no detecting source · 4 stale"
    - "Servers: 95% of findings detected, 5% inferred · 28 servers with no detecting source · 6 stale"
    - Cloud accounts / Images / Repositories: none recorded

    Each figure opens its list, and every count equals the rows: Devices 9 of 36 and 4 of 36, Technology assets 28 (All environments, Kind System) and 6. The Servers links no longer open an empty list. The Register's On filter now counts Servers (892), so the kinds there work too (COM-2690).

    For Steve: the coverage chart ("Assets with a detecting source, 90 days") still reads "How coverage moves shows here once the nightly figures have kept a day or two". Look at it tomorrow.

    Screenshots: ~/compass-uat/sprint-144/COM-2670/05–08-recheck-*.png
assignee: steve
label:
- feature
priority: medium
task_status: review
---
**Route stage 3: evidence and coverage.** Needs [3.1] and [3.2].

**Done when**
- Vulnerabilities (and the Security Dashboard) show coverage per kind of asset: endpoints, servers, cloud, images, repositories. For example: "Workstations: 72% of findings detected, 28% inferred; 41 devices with no detecting source; 12 stale".
- Each figure opens the list behind it.
- An asset with no detecting source reads **Not assessed** for its apps, never "No vulnerabilities".
- The view shows how coverage has moved over time, so adding or removing a tool shows as the needle moving.
- Polaris can answer "how much of the estate is actually scanned?".