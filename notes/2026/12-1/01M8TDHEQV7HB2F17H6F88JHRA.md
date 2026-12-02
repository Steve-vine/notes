---
id: 01M8TDHEQV7HB2F17H6F88JHRA
created: 2026-12-02T03:42:28.60366Z
updated: 2026-12-02T03:42:34.338549Z
type: task
title: 'Small wording: a feed preview''s sample table shows proper column headings (not "target_kind"), and Delete user says "1 role", not "1 roles"'
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2365
sprint: s5b5ggc
assignee: steve
label:
- improvement
priority: low
task_status: backlog
---
**Independent** (screen only). Noticed in sprint 136's last pre-UAT pass on staging (2bcb6e1c2), 2 Dec.

- **Feed preview's sample table** (Integrations ▸ a feed ▸ Preview) still shows raw column headings: "target", "target_kind", "issue". The summary above it now reads in plain words (COM-2361); the table's headings should too, with words that match the area's own screens.
- **Admin ▸ Users ▸ Delete user** dialog says "Also going: 1 roles." It should read "1 role" / "2 roles".

**Done when:** vitests cover the headings and the singular/plural; on staging both read correctly.