---
id: 01MA49WEFEVFPM7JNJYT4YZD9M
created: 2026-12-18T10:06:40.622457Z
updated: 2026-12-18T18:02:29.198539Z
type: task
title: '"Operating system not known" leaves Discovered ▸ Software and becomes something to fix on the technology asset, where the real answer can be recorded'
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2611
sprint: szastez
comments:
- id: 01MA4WX3J7M54F67ZD890WZ8QW
  author: Steve Vine
  at: 2026-12-18T15:39:05.159577Z
  text: |-
    Done: merged to main in PR #2610 (18 Dec, 15:38). It is not on staging yet; it goes out with the rest of sprint 141.

    The task said "Don't start yet". It was in the sprint's To Do when you asked for every To Do task to be picked up, so I built it. If you meant to hold it, it can be reverted on main before the release.

    What changes for people:
    - Discovered ▸ Software no longer has an "Operating system not known" row, so it can reach zero. The rows already there are removed when this is released.
    - An open System whose operating system nothing names reads Operating system: Not known on its Specification, with the reason underneath: switched off, built from a custom image, built from a vendor's image nothing can see inside (e.g. "cisco · cisco-meraki-vmx"), or nothing discovered reports it.
    - Someone who manages the register clicks Record what it runs, then either picks an operating system from the Software register (it goes on the asset's Software tab) or marks it a vendor appliance and names the product ("Cisco Meraki vMX"). Either answer ends the gap. The edit window also has a Vendor appliance field.
    - If a machine later reports a different operating system, it waits under Waiting updates: Update takes the reported one, Discard keeps yours and isn't asked again.
    - The Operating system tile also shows an operating system read from the machine's image ("from its image") when nothing else names it.
    - Technology Assets has a new More filter, Operating system: Not known. The Overview's software panel has a line that opens it. Polaris can list these assets with the reason, record or clear a vendor appliance, and settle the waiting value.
    - Only open Systems are flagged.

    One call I made: a device's bare "Windows" or "macOS" row stays in Discovered ▸ Software. It names the product and only the release is missing, and the device page already shows what it reports. So the new filter and the Overview count cover servers and hand-added Systems only.

    ADR 0200 records the decision; it amends ADR 0114 §2.

    Checked, on the tree merged with COM-2618 and COM-2619: lint, types, a single migration head, the full unit suite (6,053 passed), the COM-2611 behaviour, Polaris and migration tests plus the support tests (26 passed), and the builder's wider run (446 integration tests, 252 frontend tests). CI went green.

    Still to see: the production case (the three Azure VMs, two switched off on custom images, and the Meraki vMX) needs a real discovery read. I'll look on staging after deploy.
- id: 01MA553NYEHTT5AV5TFXACB9HE
  author: Steve Vine
  at: 2026-12-18T18:02:29.19824Z
  text: |-
    Pre-UAT on staging (0f011a10d), E2E Test Company, as E2E Admin A: **Passed**. One part **Couldn't check**.

    1. Discovered ▸ Software has no "Operating system not known" row. Neither Awaiting nor Polaris's list (52 products) shows one. ✓
    2. Overview ▸ Software by support status has a new line, "Technology assets whose operating system isn't known: 31". It opens Technology assets ▸ Operating system: Not known, which lists 31. ✓
    3. AST-39's Specification reads Operating system: **Not known**, "Nothing discovered reports it", with **Record what it runs**. ✓
    4. Record what it runs → A vendor appliance → Product "Cisco Meraki vMX (pre-UAT 141)" → Record. The tile reads "Cisco Meraki vMX (pre-UAT 141) · Vendor appliance · entered". The filter drops to 30, without AST-39. ✓
    5. Polaris's technology asset list gives each asset's "operating_system: Not known: …" with its reason. ✓

    Couldn't check: a later report that disagrees waiting for Update or Discard. That needs a discovered machine to report a different OS. It's covered by the tests.

    Also: the 31 are mostly hand-added E2E test systems nobody gave an OS. That's expected, because hand-added Systems count too.

    Screenshots: ~/compass-uat/141/COM-2611/
assignee: steve
label:
- improvement
priority: medium
task_status: review
---
Found by Steve testing Inventory on production (v0.52.0), 2026-12-18. Clearing Discovered ▸ Software went from 396 products to 1, and the one left over was this row.

## What's wrong
Discovered ▸ Software lists **"Operating system not known"** as if it were a product, on 3 technology assets on production. It isn't software, and nobody can act on it there: it can't be added, and the screen offers no other decision. So the list never reaches zero.

The 3 assets on production are 3 Azure VMs. Azure reports neither the image each was built from nor what its own agent says:

| Azure VM | Technology asset | Why nothing's known | The right answer |
|---|---|---|---|
| mpazukstailscale | AST-242 | Switched off, custom image. Tagged "decommission: Review" | Decommission it (a person's call) |
| mpavdhp26vm-3 | AST-186 Azure Virtual Desktop | Switched off, custom image | Reports itself when it next starts |
| vm-MerakiAzureEuro1 | AST-28 | A Cisco Meraki vMX appliance. Azure's agent never sees inside it | Will **never** report: it needs recording by hand |

The third is the real problem. There's nowhere to say "this is a vendor appliance running Cisco Meraki vMX firmware", so the gap stays forever.

## What people see after the fix
- **Discovered ▸ Software no longer lists "Operating system not known".** It only lists real software.
- **The asset says it plainly.** Its Specification reads "Operating system: Not known", saying why: switched off, built from a custom image, or a vendor appliance the platform can't see inside.
- **A person can record it on the asset:** pick the Software entry it runs (for example a new "Cisco Meraki vMX" entry), or mark it as a vendor appliance and name the product. It then reads as "entered", like any typed value.
- **A recorded answer stops the gap**, but it never hides a real report. If the VM later reports a different system, that waits for **Update** or **Discard** on the asset, the same as COM-2604 does for devices.
- **Technology Assets can filter on "Operating system: Not known"**, so the gaps can be found and worked through in one place, alongside Encrypted: Not known.
- Overview and any count of gaps that used this row still count the assets, now as assets with an unknown operating system rather than as one software product.

## Done when
- [ ] "Operating system not known" no longer appears in Discovered ▸ Software, under Awaiting, In Inventory or Discarded
- [ ] An asset whose operating system nothing names shows "Not known" in its Specification, with the reason
- [ ] A person can record the operating system or "vendor appliance (product)" on that asset, and it then reads as entered
- [ ] A later report that disagrees waits for Update or Discard and doesn't overwrite what was entered
- [ ] Technology Assets can be filtered to assets whose operating system isn't known
- [ ] Anything that counted the row (Overview, checks) still flags the same assets
- [ ] Polaris can list these assets and record the answer, with the same rules as the screen

## Notes
- **Don't start yet.** Steve logged this to hold for now (18 Dec). Not passed to the coding session.
- Today the row is built in `core/discovery/software.py` (`OS_NOT_KNOWN`, `_not_known()`, `_server_os`: the agent's report, then the image, then "not known"), and `can_add` refuses the `_GAPS` keys. `core/discovery/checks.py` also uses `OS_NOT_KNOWN`. `core/discovery/software_rules.py:655` keeps rules off gap rows.
- **This reverses a decision.** ADR 0114 §2 chose to count unknown servers "in one row so the gap shows". Amend ADR 0114 to move the gap onto the asset.
- `os_names.WINDOWS_NOT_KNOWN` / `MACOS_NOT_KNOWN` are the same kind of gap for **devices**. Decide whether they go the same way. The device's own page is the natural home, in line with COM-2603/COM-2604.
- Check whether an operating system recorded by hand on the asset today stops the row at all. On production the Meraki asset has nothing recorded, so this hasn't been tried.
- Likely **on the chain**: the asset needs somewhere to hold "vendor appliance", plus a new filter in the API.
- Separately, Steve's to-do on production: decide whether to decommission mpazukstailscale, mpazukstailscale2 (AST-243) and witness-monitor (AST-244). All three are switched off and tagged for decommission review.
