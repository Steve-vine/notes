---
id: 01M9XXNTPWG167DYNQ2TY9V3VV
created: 2026-12-15T22:37:54.268518Z
updated: 2026-12-15T22:37:58.518989Z
type: task
title: 'Technology asset: the Security tab becomes Vulnerabilities, a full list in the standard layout with the fixed page bar; Secrets moves to Relationships'
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2572
sprint: szastez
blocked_by:
- 01M9XXHDR2354JKAE72NZMCZY2
assignee: steve
label:
- improvement
priority: medium
task_status: todo
---
Asked for by Steve testing Technology Assets, 15 Dec 2026. Follows COM-2570 and COM-2571.

## What's wrong
After COM-2571, a technology asset's Security tab holds two cards: Vulnerabilities and Secrets. The Vulnerabilities card lists only the most severe open ones ("The 5 most severe of 919. All of them are in Vulnerabilities"). To see the rest you leave the asset for the Vulnerabilities register. It has no views, filters, search or paging, unlike every other list.

## What people see
### The tab
- It's renamed **Vulnerabilities**: Overview · Software · **Vulnerabilities** · Configuration · Patching · Relationships · Access · History.
- Its count is the open vulnerabilities, coloured by the most severe ("Vulnerabilities 919" in red when any is critical).
- It shows to whoever can view vulnerabilities, when the asset has any (open or closed). It doesn't show to anyone who can't.
- The Overview's Vulnerabilities tile and the Security health line open it.

### The list
It uses the standard list layout (COM-2570). The header, tabs, views, filters and search **stay put**, the rows **scroll** under sticky column headings, and the page bar is **fixed at the bottom** ("1–50 of 919", page numbers, Per page). Views, filters, search, sort and page are kept in the address under their own keys.
- **Views (state):** Open (default) · Overdue · Awaiting retest · Fixed · All, with counts. These are the overdue and awaiting retest pills, now as views.
- **Filters:** Severity, Kind, Source, Owner, Age, as on the Vulnerabilities register. System is left out, because it's this asset.
- **Search:** reference, title, CVE.
- **Columns:**
  - Ref;
  - Title, with its CVE or other reference beside it as on the register;
  - Severity;
  - Kind;
  - Source;
  - Owner;
  - Due / Overdue;
  - State.
- The headings sort. The default is most severe first, then the most overdue.
- A row opens the vulnerability, as on the register.
- **Open in Vulnerabilities →** stays in the head, opening the register filtered to this system, for ticking and bulk changes, which stay on the register.
- Empty states: "Nothing open." (Open view) and "No vulnerabilities match." in the body, with the bar showing only the count.

### Secrets
- The **Secrets** card (the keys this system uses) moves to **Relationships**, after Business services and Continuity, unchanged.
- It's there because a secret is a linked record, as risks, services and decisions are there.

## Done when
- [ ] On production, MPATLHVHOST1 (AST-1, 1,448 open) shows a Vulnerabilities tab paging all of them with the fixed bar, and the counts add up to the register filtered to that system.
- [ ] Views, filters, search, sort and page work and survive a reload, and changing any goes back to page 1.
- [ ] No "Security" tab remains. Old `?tab=security` links land on Vulnerabilities.
- [ ] The Secrets card shows on Relationships for an asset with secrets, with Add / link working as before.
- [ ] A person who can't view vulnerabilities sees no Vulnerabilities tab and no tile, as now.
- [ ] `brief/information-architecture.md` (*An asset page*) lists the tabs. `screen-conventions` and the Browser smoke pass.

## Notes
- **Independent** if the register's existing read is enough: it already filters by system, state, severity, kind, source and owner, and pages on the server. If a filter the tab needs isn't in it, the task joins the chain.
- Stacks on **COM-2571**, which leaves the Security tab holding just these two cards. Build after it.
- Code: `inventory/SecurityTab.tsx` (rename / replace), `vulnerabilities/SystemVulnerabilitiesCard.tsx` (the top-5 card; the User Portal's asset card uses its row and keeps working), `vulnerabilities/RegisterTab.tsx` (filters, columns, `SortableTh`, paging to follow), `secrets/SecretsCard.tsx` into `RelationshipsTab` in `pages/ContainerDetailPage.tsx`, the `securityTab()` count and `ANCHORS.vulnerabilities` landing in `technologySignals.tsx` / `TechnologyOverview.tsx`.
