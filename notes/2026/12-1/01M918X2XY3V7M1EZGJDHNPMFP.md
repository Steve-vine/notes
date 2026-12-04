---
id: 01M918X2XY3V7M1EZGJDHNPMFP
created: 2026-12-04T19:36:07.870299Z
updated: 2026-12-04T22:24:03.660102Z
type: task
title: Pointers to the old Inventory ▸ Settings for cloud accounts lead to the right integration tile's Configure tab
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2434
sprint: s5b5ggc
comments:
- id: 01M91JGDNA2E6ATX5W9WY6B5WH
  author: Steve Vine
  at: 2026-12-04T22:23:58.63398Z
  text: |-
    Built and merged: PR #2429 (a143ce52e), 4 Dec 22:23 UTC. No migration.

    What people now see:
    - AWS, Azure and Google Cloud tiles' Status tab: a read that didn't finish says "Read now on the account's row, on this tile's Configure tab, to try again." (it used to send people to Inventory ▸ Settings).
    - Inventory ▸ Discovered with nothing waiting, for an Inventory admin: "Connections are set up on their integrations, under Admin ▸ Integrations", with "Admin ▸ Integrations" linking there. Others still see only "Nothing is awaiting a decision."
    - Polaris's connection list gives each connection and organisation its own place: the tile's Configure tab (where Read now, Test and Edit are). AWS, Azure and Google Cloud go to their own tiles; directory servers to the Active Directory tile, or the Microsoft tile when they come from Entra ID alone. Polaris no longer hands out /inventory/settings, and its description says where each connection is set up.
    - Wording about review intervals still points at Inventory ▸ Settings, where they still live.

    Notes: Polaris's single settings link is replaced by a link per connection. The Discovered empty state links to the Admin ▸ Integrations gallery rather than one tile, since it covers every kind of connection. Developer-only code comments still mention Inventory ▸ Settings; none reach the screen, Polaris or the API description. Every other "tab=settings" link is another area's own Settings tab, so they're unchanged.

    Pre-UAT on staging after deploy: a failed cloud read's Status text names the Configure tab; Discovered empty state links to Admin ▸ Integrations; Polaris's connection links open the right tile's Configure tab.
assignee: steve
label:
- bug
priority: low
task_status: review
---
**From Steve's testing on production, 4 Dec**, while connecting the AWS account "Production".

Cloud accounts moved off Inventory ▸ Settings onto their integration tiles (ADR 0128 §8, COM-1360). Three places still send people to the old page:

## What's wrong
1. **The AWS, Azure and Google Cloud tiles' Status tab.** When an account's read fails it says "Read now on the account, in Inventory ▸ Settings, to try again." Read now is on the tile's own **Configure** tab now, in the accounts card, on the account's row.
2. **Polaris's connection list** (inventory_list_connections) gives `settings_page` as `/inventory/settings`. That page doesn't exist; Inventory's Settings is a tab, `/inventory?tab=settings`, and it no longer holds accounts.
   - Steve asked "where is Read now?" because of this.
   - Return the right place for each connection instead: `/admin/integrations/aws?tab=configure`, `…/azure?tab=configure`, `…/gcp?tab=configure`. Directory servers go to the Active Directory or Microsoft tile.
   - Check the tool's description and any Polaris wording that says accounts are set up "on Inventory ▸ Settings".
3. **Inventory ▸ Discovered, when nothing is waiting.** For an Inventory admin it says "Connections are set up under Settings" and links to Inventory's Settings tab. That tab now holds only the review intervals and a note pointing elsewhere. Link to **Admin ▸ Integrations** instead (wording such as "Connections are set up on their integrations, under Admin ▸ Integrations").

Review intervals do still live on Inventory ▸ Settings, so wording about those is right and stays.

## Done when
- On staging:
  - a failed cloud read's Status text names the tile's Configure tab;
  - the Discovered empty state links to Admin ▸ Integrations;
  - Polaris's connection list links each connection to its own tile's Configure tab, and the link opens the right card.
- No user-facing text or Polaris output points accounts at Inventory ▸ Settings or `/inventory/settings`.
- Tests are updated to match.

Independent: no migration, no API shape change, but Polaris text changes.