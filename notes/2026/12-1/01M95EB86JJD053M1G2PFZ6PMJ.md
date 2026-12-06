---
id: 01M95EB86JJD053M1G2PFZ6PMJ
created: 2026-12-06T10:28:12.626819Z
updated: 2026-12-06T11:43:41.801585Z
type: task
title: Microsoft 365's integration page loses its "What we use it for" tab, which no longer does anything, and says where Microsoft 365 evidence comes from instead
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2464
sprint: s5b5ggc
comments:
- id: 01M95GD2KZ1QRY5YBXZJEC5GX0
  author: Steve Vine
  at: 2026-12-06T11:04:09.599813Z
  text: |-
    Built and merged: PR #2461 (squash 50ad402cc). No migration; one API change (schema.d.ts regenerated): the "what each connection is used for" read gains `evidence_for`. Every check green first time.

    What people now see:
    - Microsoft 365's integration page has no What we use it for tab; an old link to it opens Overview.
    - Overview ends with a "Microsoft 365 evidence" section: "Microsoft 365 evidence is collected through a Microsoft Graph Collection integration, not this connection." Then either "<Company> collects it through <name>", each name linking to that integration's What we use it for tab, or, with none, **Set one up** (Collection ▸ new).
    - While any check on the install still reads through the old connection, a yellow note says how many and how to move them (Evidence Collection, flagged "Reads through Access Control's connection: re-create", then Re-create).
    - AWS, Azure, Active Directory and every Collection integration keep the tab.
    - Polaris lists Microsoft 365 only while checks still read through it, and points at the company's Graph integration(s), or at setting one up, instead of the removed tab. Each Graph integration is marked as carrying Microsoft 365 evidence.
    - Ticks already saved on the old connection are kept but not shown; Re-create still offers them to the integration a check moves to.

    Decision for Steve: Compass recognises a Graph Collection integration as Microsoft 365's source when its address is on the same host Access Control's own Microsoft 365 connection reads (taken from the existing core setting, so no service name is written into collection code). One integration pointed at a proxy or a sovereign cloud (e.g. graph.microsoft.us) wouldn't be recognised. ADR 0154 has an Amended block.

    Pre-UAT on staging: no tab and the note (with and without a Graph integration) in E2E Test Company; the other tiles keep their tab; light and dark.
- id: 01M95JNF793924SZSYN33K45X1
  author: Steve Vine
  at: 2026-12-06T11:43:41.801407Z
  text: |-
    Pre-UAT on staging (main 50ad402cc), E2E Test Company as E2E Admin B: **Passed** (the "has one" case is Couldn't check).
    - Admin ▸ Integrations ▸ Microsoft 365 has Overview, Configure, Features and Status, and no What we use it for tab. /admin/integrations/microsoft?tab=uses opens on Overview.
    - Overview ends with "Microsoft 365 evidence": "Microsoft 365 evidence is collected through a Microsoft Graph Collection integration, not this connection." and "E2E Test Company has no Microsoft Graph Collection integration yet. Set one up". Set one up opens Add a Collection integration.
    - No yellow "still read through the old connection" note, which is correct: no check in E2E reads through it.
    - AWS, Azure, Active Directory and a Collection integration (Datadog) still have the What we use it for tab.
    - Light and dark at 1440 and 1100 px: readable, nothing clipped.
    Couldn't check: the "has one" case (staging has no Graph Collection integration, and adding one would show to every company). On production, Moneypenny's Microsoft 365 Overview should say "Moneypenny collects it through <name>", each name linking to its What we use it for tab, plus the yellow count while the old check remains.
    Screenshots: ~/compass-uat/sprint-136/COM-2464/
assignee: steve
label:
- improvement
priority: low
task_status: review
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