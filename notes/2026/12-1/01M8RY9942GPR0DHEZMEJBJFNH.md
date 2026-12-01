---
id: 01M8RY9942GPR0DHEZMEJBJFNH
created: 2026-12-01T13:56:37.634646Z
updated: 2026-12-01T13:56:39.541197Z
type: task
title: 'Add several at once from Discovered: selected resources each become their own technology asset, and selected software each becomes its own Software entry (or all match one entry), with shared details filled in once'
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2342
sprint: s5b5ggc
assignee: steve
label:
- improvement
priority: medium
task_status: backlog
---
**On the chain** (adding many in one go, all or none: an API change). Sits beside COM-2339 to COM-2341. A rule handles what keeps arriving, and this handles a one-off batch picked by hand. Steve, 1 Dec, testing production.

## What's there now
- **Discovered ▸ Software**: selecting several only offers **Discard**. Adding to the Software register, or matching to an entry, is one at a time from each item's own window. With 53 waiting from two servers, adding the ~31 that matter means 31 trips through the form.
- **Discovered ▸ Resources**: selecting several offers **Add to Inventory as one asset** (all the selected resources become a single technology asset), **Add to an existing asset**, **Discard** and a rule. There's no way to make each selected resource **its own** asset in one go.

## What people see
### Software (selection on Awaiting a decision)
- **Add each to Software** opens one window with:
  - **shared details**, filled in once and applied to every new entry: type, owner, co-owners and review interval
  - **a list of what will be made**, one row per selected item: its name and version as found, editable, a tick to leave it out, and Compass's **suggested product link**, which the person can confirm by ticking it in the same window
- Saving makes all the entries together, or none if any fails (the window says which and why). Each shows under In Inventory (COM-2339) with the person as filer.
- **Match all to an entry** counts every selected item as part of one existing Software entry, e.g. the Visual C++ runtimes as part of the Redistributable.
- **Discard** stays as it is.

### Resources (selection on Awaiting a decision)
- **Add each as its own asset**, beside the existing **Add to Inventory as one asset**, opens one window with:
  - **shared details** filled in once: owner, criticality, review interval, Hosting, and Location (once COM-2332 is in)
  - **a list of the assets to be made**, one per resource: the name taken from what was found, editable, with a tick to leave one out
- All are made together or none, and each resource is then beneath its own asset, filed by the person.
- The button names say which is which: "as one asset" vs "each as its own asset".

### Both
- Only someone who can manage the Inventory sees these. Every entry or asset made is in the activity log as the person's, with one line for the batch ("added 12 pieces of software to the Software register").
- **Polaris** can do the same: add several pieces of discovered software as entries, or several resources as their own assets, with the same shared details and all-or-none. It lists exactly what it will make and asks before saving.

**Done when:** on staging, as E2E Admin A in E2E Test Company, with discovered software and resources waiting (seeded if needed): selecting five pieces of software and Add each to Software makes five entries with the shared owner and type, with names editable and confirmed product links; an unticked row isn't made; Match all to an entry files them under one entry; selecting three resources and Add each as its own asset makes three assets with the shared details, each with its resource beneath it; "Add to Inventory as one asset" still makes one; a failure saves nothing; a viewer sees no buttons; and the Browser smoke crawl still walks both views.