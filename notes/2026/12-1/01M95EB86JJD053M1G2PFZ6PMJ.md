---
id: 01M95EB86JJD053M1G2PFZ6PMJ
created: 2026-12-06T10:28:12.626819Z
updated: 2026-12-06T10:28:26.339113Z
type: task
title: Microsoft 365's integration page loses its "What we use it for" tab, which no longer does anything, and says where Microsoft 365 evidence comes from instead
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2464
sprint: s5b5ggc
assignee: steve
label:
- improvement
priority: low
task_status: active
---
**From Steve, 6 Dec**, while reviewing whether "What we use it for" is still useful.

## Why
- Microsoft 365 evidence now comes only from a read-only Microsoft Graph **Collection integration**, never from Access Control's connection.
- Polaris already says so: `posture_list_connection_uses` reports Microsoft 365 with `no_longer_a_source` and `set_up_instead`.
- Yet Admin ▸ Integrations ▸ Microsoft 365 still has a **What we use it for** tab (`IntegrationPage.tsx` `USES_TAB`, platform `graph` in `core/collection/uses.py` `_CORE_TILES`). Ticking it changes nothing for new checks.
- On Moneypenny it reads "Not told yet". One check on the install still reads through the old connection until it's re-created.
- AWS, Azure and Active Directory keep the tab; Collection integrations keep it.

## What people see
- **Microsoft 365's page has no What we use it for tab.**
- Where the tab was (Overview, or a short note on the page), one line explains: "Microsoft 365 evidence is collected through a Microsoft Graph Collection integration, not this connection." It's followed by either:
  - **Set one up** (to Collection ▸ new), if the company has none; or
  - the name of the Graph Collection integration(s) it has, each linking to its own What we use it for tab.
- While checks still read through the old connection, the same note names how many, and how to re-create them, as `no_longer_a_source` does today.
- Polaris's `posture_list_connection_uses` keeps listing Microsoft 365 only while checks still read through it (as now), and links to the Graph integration instead of `?tab=uses`.

## Notes
- Any existing ticks on Microsoft 365 rows (`ConnectionUse` with key `graph`) are no longer shown. Leave the rows (append-only history, activity log). If a deep link to `?tab=uses` arrives, it opens Overview.
- No migration and no API change expected; if one turns out to be needed, the task joins the chain.

## Done when
- In E2E Test Company on staging, Microsoft 365's page shows no What we use it for tab, and shows the note with the right link for both "has a Graph integration" and "has none".
- AWS, Azure, Active Directory and Collection integrations still have the tab.
- Vitest covers the tab's absence and the note.