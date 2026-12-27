---
id: 01MAPD14W0GE5JQ1JJ0ZNHKP8Z
created: 2026-12-25T10:48:00.128692Z
updated: 2026-12-27T09:48:58.914055Z
type: task
title: Polaris can change or clear the Security Feed product a Software entry is linked to
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2724
sprint: shmmcvn
comments:
- id: 01MAPEZGZE074K1CGEMWBVSHD8
  author: Steve Vine
  at: 2026-12-25T11:22:04.142778Z
  text: 'Built and merged: #2713, commit b752705f. Polaris has two new tools in the Security Feed area. One lists each entry''s link (Confirmed, Suggested, Not tracked or No match) and can find a product to link to. The other works on one or several entries: link to a product, mark Not tracked, or undo. It shows the change first and saves only once confirmed, and the activity log records it as the person via Polaris. No API change. Tests: new integration tests, plus the existing Security Feed assistant tests (79 passed) and the full unit suite. Deploying to staging with COM-2723 and COM-2725.'
- id: 01MAPJQTH3N24JTYBMP7E9FEGE
  author: Steve Vine
  at: 2026-12-25T12:27:46.083096Z
  text: 'Pre-UAT: **Couldn''t check** on staging b752705f7. The staging Polaris connector still offers its old tool list, so security_feed_list_product_links and security_feed_set_product_link don''t appear to me yet; this happened with COM-2717 too. The integration tests cover preview, confirm, not tracked, undo, the refusals and the activity log. After the release I''ll use them on Moneypenny production for the 10 entries Steve decided on (SFT-53, 56–61, 221, 186, 219). Steve: once the connector refreshes, ask Polaris "which Security Feed product is SFT-56 linked to?" and check it lists it as Confirmed, linked to SQL Server.'
assignee: steve
label: null
priority: high
task_status: done
---
Found 25 Dec in production setup step 7. Steve decided that 10 of Moneypenny's Software entries should move as the products their titles name, not the product an old Security Feed link says. The drivers and tools are:
- Microsoft ODBC Driver 17 and 18, the OLE DB Driver 18 and 19, the Command Line Utilities 15 and the SQL Server 2012 Native Client, all linked to SQL Server
- Microsoft SQL Server Extension and Kerberos Configuration Manager for SQL Server, linked to SQL Server
- Edge WebView2 Runtime, linked to Edge
- Azure PowerShell, linked to PowerShell

Only the Security Feed ▸ Products screen can change or undo that link. Polaris has no tool for it, so the move keeps refusing: "its Security Feed link says microsoft/sql-server, its titles microsoft/odbc-driver-for-sql-server".

**Done when:**
- Polaris can, for one or several Software entries in a company:
  - show the Security Feed product each is linked to (confirmed, suggested or not tracked)
  - link it to another product
  - mark it not tracked
  - undo the link so it goes back to Compass's suggestion
- Same rights as the screen. It asks first and previews what changes, and the activity log records it as the person via Polaris.
- Tested against real Postgres.