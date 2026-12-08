---
id: 01M95HSR3PNWP23SWHMCB0WFSQ
created: 2026-12-06T11:28:33.398878Z
updated: 2026-12-08T14:46:34.206153Z
type: task
title: A decommissioned asset no longer counts as sharing an IP address (or serial number) with a live one
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2465
sprint: sb9n123
comments:
- id: 01M9B0Q1CZFQQB1VGYEXCZJ6RM
  author: Steve Vine
  at: 2026-12-08T14:25:25.407239Z
  text: |-
    PR #2463 (auto-merge on): https://github.com/RootCause-IT/compass/pull/2463

    A decommissioned asset no longer counts as sharing with a live one. That covers the IP "also on" flag beside each address, the serial number "also on" flag, Inventory ▸ Technology's Shares an IP address filter, and the form's as-you-type checks for an IP address and a serial number. A decommissioned asset's own page still names the live asset that holds its address or serial now. Reopening it brings the flags back. Polaris reads the same lists, so it follows the same rule. The top-bar address search still finds decommissioned assets, which is deliberate: that is history.

    Test: test_a_decommissioned_asset_shares_nothing_with_a_live_one_until_reopened covers the IP address, the serial number, the filter, both form checks, the decommissioned asset's own page, and reopening. 53 related integration tests pass locally.
assignee: steve
label:
- bug
priority: low
task_status: review
---
**From Steve, 6 Dec**, while tidying Moneypenny's Inventory on production.

## What happened
- Merged duplicates the way we recommend: moved the sighting to the asset we kept and decommissioned the duplicate.
  - AST-175 → AST-119 (MPWXHopOn1).
  - AST-62 and AST-64 → AST-183 Twingate Connectors.
- Afterwards, Inventory ▸ Technology's **Shares an IP address** filter still listed AST-119 and AST-183.
- Each IP address on those two assets still says it is "also on" the decommissioned duplicate.
- A decommissioned asset is no longer in use, so it holds that address only as history. It shouldn't flag the live asset, and the live asset can't be cleared without editing a frozen record.

## What people see
- **Shares an IP address** (filter and the flag beside each address) counts only assets that aren't decommissioned. Live, offline and deprecated assets still count.
- The same applies to **serial number "also on"** (`serial_number_also_on`), which has the same blind spot.
- **On a decommissioned asset's own page**, its addresses may still say which live asset now has them. That's useful history; the flag simply doesn't work the other way round.
- **Reopening** a decommissioned asset brings the flag back if the address is still shared.
- Polaris (`inventory_list_technology_assets` with `shares_ip_address`, and `also_on` on each address) follows the same rule.

## Where (for the builder)
- IP `also_on` and the list filter: `api/v1/containers.py` `ip_shared` query parameter and whatever builds each address's `also_on`.
- Serial: `core/inventory_hardware.py` `also_on()` and the single-asset serial lookup. Both filter only on `deleted_at`, not on decommissioned status.
- Polaris filters client-side on `also_on` (`assistant/tools/inventory_technology.py` ~l.694), so fixing the source fixes it.

## Done when
- In E2E Test Company on staging, two assets share an IP address and a serial number. Decommission one: neither the filter nor the live asset's flag shows the share. Reopen it: both come back.
- Integration test covers IP and serial, decommissioned and reopened.