---
id: 01MARQR0QCG8E3QNCWKHB8BTM0
created: 2026-12-26T08:33:44.17271Z
updated: 2026-12-27T09:48:51.516261Z
type: task
title: The software move names the discovered titles behind an entry's product when it can't move it
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2727
sprint: shmmcvn
comments:
- id: 01MARV1JNX83A9PNP78QSQV9R3
  author: Steve Vine
  at: 2026-12-26T09:31:23.19754Z
  text: |-
    Pre-UAT on staging 50b576e90 (26 Dec, E2E Test Company): **Couldn't check**.
    Steps: ran the software move's dry run for E2E Test Company.
    Seen: the dry run works (23 entries, 12 problems). But every entry that can't move there says "no product in the map matches its title or what discovery found", so none has a product that came from discovered titles. Nothing exercises the new wording. The integration test covers it.
    For Steve: after the next release, run the move's dry run on Moneypenny. SFT-186 (Microsoft SQL Server Extension) and SFT-219 (Kerberos Configuration Manager for SQL Server) should end with "Discovery found it as “…” (publisher)".
assignee: steve
label: null
priority: medium
task_status: done
---
Found 26 Dec on Moneypenny production. SFT-186 "Microsoft SQL Server Extension" and SFT-219 "Kerberos Configuration Manager for SQL Server" are read as SQL Server "from discovered titles". They can't move: "a second entry for SQL Server, but it has no version". Rules on each entry's own name (exact, and starts with) change nothing, because the deciding titles are something else, and nothing on screen or in Polaris says what they are.

**Done when:**
- When an entry's product came from discovered titles and the entry can't move, its problem names those titles (with publisher), so a person or Polaris can write the rule that places it.
- Tested against real Postgres.
- After the release, SFT-186 and SFT-219 are placed on Moneypenny using what it shows.