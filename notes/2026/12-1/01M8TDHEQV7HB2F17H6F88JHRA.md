---
id: 01M8TDHEQV7HB2F17H6F88JHRA
created: 2026-12-02T03:42:28.60366Z
updated: 2026-12-02T23:53:08.217033Z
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