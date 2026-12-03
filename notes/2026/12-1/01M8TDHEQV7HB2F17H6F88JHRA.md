---
id: 01M8TDHEQV7HB2F17H6F88JHRA
created: 2026-12-02T03:42:28.60366Z
updated: 2026-12-03T03:05:05.481881Z
type: task
title: 'Small wording: a feed preview''s sample table shows proper column headings (not "target_kind"), and Delete user says "1 role", not "1 roles"'
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2365
sprint: s5b5ggc
comments:
- id: 01M8WJT6Z3F7QSXH3QXT4JJN6K
  author: Steve Vine
  at: 2026-12-02T23:53:07.292534Z
  text: |-
    Merged: PR #2387 (dc8647111), 2 Dec 23:52. Screen only, no migration, no API change.

    What people now see
    - A feed's Preview sample table has proper column headings, the area's own names for each field (the same words as the feed's editor): Target, Kind of target, Issue, Title, Severity, CVSS score for Vulnerabilities; Name, Kind, Category, Created for Inventory; Owner, Expires, Last used for Secrets.
    - The same headings wherever that sample shows: a run held for review, a feed Polaris proposes, and Polaris's check of a held or broken feed.
    - A field the area has no name for reads as a sentence ("last_checked_at" → "Last checked at"); no heading shows an underscore.
    - A feed Polaris proposes names an empty field the same way ("Left empty, Created: …").
    - Admin ▸ Users ▸ Delete user: "Also going: 1 role, 3 API tokens, 1 notification." Singular for one, plural otherwise.

    For Steve: a few headings read slightly oddly ("The service's ID", "How to fix it") because they match the feed editor's own field names. The values in the table are as the service sent them.
- id: 01M8WXSCFQ1ZTRQAGW2C23GE7B
  author: Steve Vine
  at: 2026-12-03T03:04:54.51912Z
  text: |-
    Pre-UAT: **Passed**, except one step I **Couldn't check**: a Vulnerabilities feed's headings (staging 89428eb1b, as E2E Admin A)

    - **Feed preview headings:** on Integrations ▸ E2E test CRM database (read, UAT 132) ▸ Feeds ▸ CRM_TEST users (UAT 134) ▸ Preview, the summary reads "3 items read, 3 mapped. It would make 3 already open, 3 updated." The sample table's headings are The service's ID, Name, Kind, Category, Facts and Status: Inventory's own words, with no underscores. Nothing was saved.
    - **A Vulnerabilities feed's headings (Target, Kind of target, Issue…): Couldn't check.** E2E Test Company has no Vulnerabilities feed. The ones that exist (Nessus, GitHub) read Moneypenny's real accounts, so I didn't preview them. Steve: open the preview of GitHub ▸ Dependabot alerts (or Nessus ▸ Findings) and check the headings read Target, Kind of target, Issue, Title, Severity….
    - **Delete user:** I opened the dialog only and pressed Cancel each time; nobody was deleted. E2E Viewer's reads "Also going: 1 role, 73 notifications." E2E Admin B's reads "Also going: 2 roles, 608 notifications, 4 content-reviewer assignments." So it says role for one and roles for two.

    Seen, for Steve (not a defect; the build comment says the values are shown as they come): in the Inventory preview the values themselves read raw, e.g. Category "compute", Status "present", and Facts as {"display_name":"Ada Lovelace"}. Only the headings were in this task.

    Screenshots: ~/compass-uat/sprint-136/COM-2365/ (01-inventory-feed-preview-headings, 02-delete-user-1-role).
    Left in E2E Test Company: nothing.
assignee: steve
label:
- improvement
priority: low
task_status: review
---
**Independent** (screen only). Noticed in sprint 136's last pre-UAT pass on staging (2bcb6e1c2), 2 Dec.

- **Feed preview's sample table** (Integrations ▸ a feed ▸ Preview) still shows raw column headings: "target", "target_kind", "issue". The summary above it now reads in plain words (COM-2361); the table's headings should too, with words that match the area's own screens.
- **Admin ▸ Users ▸ Delete user** dialog says "Also going: 1 roles." It should read "1 role" / "2 roles".

**Done when:** vitests cover the headings and the singular/plural; on staging both read correctly.