---
id: 01M8RY9942GPR0DHEZMEJBJFNH
created: 2026-12-01T13:56:37.634646Z
updated: 2026-12-02T01:49:14.367125Z
type: task
title: 'Add several at once from Discovered: selected resources each become their own technology asset, and selected software each becomes its own Software entry (or all match one entry), with shared details filled in once'
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2342
sprint: s5b5ggc
comments:
- id: 01M8SYWXQGVN128PHKD6YM2ADF
  author: Steve Vine
  at: 2026-12-01T23:26:35.760704Z
  text: |-
    Built and merged in two PRs, no migration:
    - **#2358** (c65e7c9f8): add several at once
    - **#2359** (4dfb594e7): Match all to an entry, which needed COM-2340's "counted as part of" record

    What people now see:
    - **Discovered ▸ Resources:** with two or more resources selected, **Add each as its own asset** sits beside **Add to Inventory as one asset**.
      - Shared details are filled in once: owner (starts as you), co-owners, criticality, review interval, Hosting and Location. Hosting starts as found when all the selected resources agree; left blank, each keeps its own.
      - One row per asset: its name from the resource (editable), its kind (as Compass proposes, changeable) and a tick to leave it out.
      - Each asset is made with its resource beneath it, filed by you.
    - **Discovered ▸ Software:** the selection bar has **Add each to Software**, **Match all to an entry**, **Discard** and the rule button.
      - **Add each to Software** fills in type, owner, co-owners and review interval once (a blank type keeps each as found). One row per piece shows its title and version (editable), a tick to leave it out, and Compass's **suggested product link** to confirm by ticking. Software the register already has says so and starts unticked. Only Security Feed managers can tick a link.
      - **Match all to an entry** asks for the Software entry they all count as, e.g. the Visual C++ runtimes as the Redistributable. If the entry has no discovered software of its own, the first selected is matched to it and the rest count as part of it; otherwise all count as part of it. The window says which before saving. Each then shows under In Inventory with that entry, filed by you, and Undo sends each back.
    - **All or none:** if any row fails, nothing is saved, and the window says "Nothing was saved" and marks each failing row with the reason.
    - **Activity log:** each new entry or asset is logged as usual, plus one batch line on the company ("added 12 pieces of software to the Software register from Discovered ▸ Software").
    - Only Inventory managers see these buttons.
    - **Polaris** has tools to add several pieces of discovered software as entries, several resources each as their own asset, and to match several to one entry. Each lists what it would do first and saves only on confirm.

    Decisions:
    - **Type and Hosting can be left blank**, meaning "each as found", so a shared choice can't turn a database engine into an operating system.
    - **Resource rows have a kind picker**, so an unclear resource isn't forced into the wrong kind.
    - **Confirming a product link needs the Security Feed right**, as on Security Feed ▸ Products.
    - **Add each as its own asset only appears with two or more selected**, because with one it's the same as Add to Inventory.
    - The batch line is filed under the company, since a batch has no single record.
- id: 01M8T723QZBYDT4SJR7FSD9YRD
  author: Steve Vine
  at: 2026-12-02T01:49:14.366888Z
  text: |-
    Pre-UAT: **Passed for software; resources and the viewer step: Couldn't check** (staging 958a8994e, E2E Admin A, E2E Test Company)

    Software:
    1. Add each to Software: I selected 7 (Datadog, Azure CLI, Edge WebView2, Python 3.9, Sentinel, SSMS 18, WinSCP 6). One window showed:
       - shared details: type (blank = "Each as found"), review interval, owner, additional owners
       - one row per item, with editable title and version, an Add tick, and a suggested product link to tick
       WinSCP said "Already in the register as SFT-36" and started unticked.
    2. All or none: I ticked WinSCP anyway and pressed Add 7. The window said "Nothing was saved", marked the WinSCP row "WinSCP 6 already exists in this company (SFT-36)", and the Software register count was unchanged (no Datadog entry). **Passed.**
    3. Then I unticked WinSCP and Sentinel. Shared type Infrastructure software, review 9 months, Python's title edited to "COM-2342 pre-UAT Python", and the four suggested links ticked. Add 5 entries made SFT-47–51, each under In Inventory filed by You:
       - type Infrastructure software, owner E2E Admin A, next review Sep 2027 (9 months)
       - the edited title kept
       - Azure CLI, Edge, Python and SSMS links CONFIRMED on Security Feed ▸ Products
       Sentinel stayed waiting. The activity log has one batch line: "added 5 pieces of software to the Software register from Discovered ▸ Software (SFT-47 … SFT-51)". **Passed.**
    4. Match all to an entry: VC++ 2022 Additional and Minimum Runtime → test entry SFT-40. The window said which first ("SFT-40 is matched to … Additional Runtime 14 … the rest are counted as part of it"). In Inventory then showed Additional → SFT-40 and Minimum → "Part of SFT-40", both by You, plus a batch line in the log. **Passed.**

    Resources: **Couldn't check.**
    - Only one resource is waiting: a Collection-feed CRM account. Filing it can't safely be undone, because taking a Collection-feed resource out deletes it (COM-2360).
    - The only other resources are the three agent servers already in Inventory. Detaching them would move their installed software and vulnerabilities.
    - With the one resource selected, the bar shows Add to Inventory / Add to an existing asset / Discard / Always do this, and no "each as its own" (as designed for one).
    - Steve: with two or more resources waiting, check that Add each as its own asset makes one asset per resource with the shared details, and that "Add to Inventory as one asset" still makes one.

    Viewer sees no buttons: **Couldn't check.** No test account can view the Inventory without managing it: Viewer, Analyst, Assessor and Access Manager are all refused the Inventory.

    Small note: the failed batch used up reference numbers. The successful batch got SFT-47–51; SFT-41–46 were never made.

    Left as found: all filings undone (back to 60 waiting), SFT-40 and SFT-47–51 deleted.
    Screenshots: ~/compass-uat/sprint-136/COM-2342/.
assignee: steve
label:
- improvement
priority: medium
task_status: review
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