---
id: 01M9XWVW2A4TZ1VA6SDTMSNFWY
created: 2026-12-15T22:23:43.690563Z
updated: 2026-12-16T02:31:36.684341Z
type: task
title: 'Asset pages (Technology, Data, Software): the tab bar sits under the header, and the fact tiles move into the Overview tab'
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2569
sprint: szastez
comments:
- id: 01M9Y3CPVYPJH39R3WA81NJ7X2
  author: Steve Vine
  at: 2026-12-16T00:17:46.878154Z
  text: |-
    Done — merged in PR #2559. Not on staging yet; it goes with the rest of the sprint.

    What people see, on a technology, data and software asset page:
    - The tab bar comes straight under the header (name, reference, status, actions).
    - The fact tiles are the first thing on Overview, above its cards — the same tiles, values, colours and links; RTO / RPO still offer Update or Discard for a value waiting from the BIA.
    - Every other tab starts right under the tab bar, with no tiles. Switching tabs no longer moves the tab bar, and a link such as ?tab=history lands with that tab's content at the top.
    - Narrow screens: the tiles wrap at the top of Overview, as before.

    Checks: new tests on all three pages (the tiles sit inside Overview after the tab bar, and are gone on another tab); the three page test files pass; typecheck, lint and format clean; CI green. IA brief (An asset page) updated: header, then tabs; the facts row opens Overview alone.
- id: 01M9YB1RFCSJYK5JY0AAXBXK3R
  author: Steve Vine
  at: 2026-12-16T02:31:36.684079Z
  text: |-
    Pre-UAT on staging afa60011d (E2E Test Company): **Passed.**
    - Technology assets AST-69 and AST-32, data assets and software asset SFT-35 put the tab bar straight under the header.
    - The fact tiles (Environment, Criticality, Classification, Vulnerabilities, Encrypted, RTO / RPO, Owner, Last seen) sit at the top of Overview only. Switching to Software, Vulnerabilities and the other tabs leaves them behind.
    Screenshot: ~/compass-uat/sprint-141/COM-2569/
assignee: steve
label:
- improvement
priority: medium
task_status: review
---
Asked for by Steve testing Technology Assets, 15 Dec 2026.

## What's wrong
On each asset page, the row of fact tiles sits between the header and the tab bar, so every tab shows it. That covers technology (Environment, Criticality, Classification, Vulnerabilities, RTO / RPO, Owner, Last seen), data and software assets. On Software, Security, Relationships, Access and History the tiles push the tab's own content down and repeat what Overview already shows.

## What people see
On a **technology asset**, a **data asset** and a **software asset** page:
- The **tab bar comes straight under the header** (name, reference, status, actions).
- The **fact tiles are the first thing on the Overview tab**, above its cards. They're unchanged: the same tiles, values, colours and links, and the RTO / RPO tiles still offer Update or Discard for a value waiting from the BIA.
- **Every other tab** (Software, Security, Relationships, Access, History, and each page's own tabs) **has no tiles**. Its content starts right under the tab bar.
- Switching tabs no longer moves the tab bar up or down.
- A link that opens a page on a tab other than Overview (e.g. `?tab=security`) lands with the tab's content at the top.

## Done when
- [ ] On all three pages, tabs are directly under the header, the tiles show only on Overview, at its top.
- [ ] Nothing that was in a tile is lost from the page: each still shows on Overview, and its waiting value can still be settled there.
- [ ] Narrow screens: the tiles wrap at the top of Overview as they do now.
- [ ] `brief/information-architecture.md` → *Screen conventions* (*An asset page*) updated: header, tabs, then on Overview the facts row.
- [ ] Page and kit tests updated; the Browser smoke still passes every tab for each test account.

## Notes
- **Independent**, front end only.
- Code: `pages/ContainerDetailPage.tsx` (`<TechnologyFacts>` before `<DetailTabs>`), `pages/DataAssetDetailPage.tsx` (`<DataAssetFacts>`), `pages/SoftwareAssetDetailPage.tsx` (`<SoftwareFacts>`). Move each into its Overview panel, above `DetailColumns`. `components/kit/DetailTabs.tsx` is used only by these three pages.
- Touches the same pages as COM-2565 (Encrypted fact on technology assets) and COM-2567 (Overview's right-hand column). Merge after those or rebase onto them.
