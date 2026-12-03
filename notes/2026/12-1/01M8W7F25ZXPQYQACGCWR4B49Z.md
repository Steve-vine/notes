---
id: 01M8W7F25ZXPQYQACGCWR4B49Z
created: 2026-12-02T20:34:47.615318Z
updated: 2026-12-03T03:12:14.548626Z
type: task
title: A "Compass checks" vulnerability's title names the problem, not the server (e.g. ".NET 8 is out of support"), so grouping by issue reads right; the server stays in the description
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2373
sprint: s5b5ggc
comments:
- id: 01M8W7SCPTZ22G9E2CMZEWPERT
  author: Steve Vine
  at: 2026-12-02T20:40:26.074789Z
  text: |-
    Sweep of every vulnerability source (2 Dec): Compass checks is the only built-in source that puts a system name in the title. Production: .NET 8 (3 systems) and .NET 6. Staging examples to test against:
    - "srv-rig-rocky runs Python 3.9…"
    - "MPUSASQLDS runs Windows Server 2012 R2, which Microsoft stopped supporting…"
    - "MPUSASQLDS runs SQL Server 2012…"
    - "The directory account of mpazsqlvm3 is disabled, yet it is still part of this asset."
    - "mpazsqlvm3 has not signed in to the directory for over 90 days."
    Checked clean: Server agent (post COM-2312), AWS, Azure/GCP (code), Nessus, Version match, Security Feed, pen tests (a pen-test title naming a host is how the tester wrote it), recorded by hand. Collection feeds take the service's own title: a service that puts a host in it would need a feed setting, not code (ADR 0147).
- id: 01M8WE8WSNW7JK840PKT4ED3AA
  author: Steve Vine
  at: 2026-12-02T22:33:45.525249Z
  text: '2 Dec: Steve agreed a vulnerability title standard, COM-2385 (series 2385–2388). The title names the problem in sentence case, with no system, no reference and no trailing full stop. References go in their own field, and the source''s title is kept. This task''s new Compass-check titles should follow it, e.g. ".NET 8 is out of support", "Storage isn''t encrypted at rest". If COM-2385''s references field lands first, use it.'
- id: 01M8WHKKMJFYMY54BKBN2P8ANY
  author: Steve Vine
  at: 2026-12-02T23:32:02.322443Z
  text: |-
    Merged: PR #2382 (dc57105c2), 2 Dec 23:31. No migration, no API change.

    What people now see
    - A Compass checks vulnerability is titled by the problem, the same on every system, so Vulnerabilities grouped by issue reads right:
      - Software out of support: ".NET 8 is out of support", "SQL Server 2012 is out of support", "Python 3.9 is out of support".
      - Resource checks: "Storage isn't encrypted at rest", "Reachable from the internet", "Public access isn't blocked", "Unencrypted connections are allowed", "Automated backups are switched off", "Backups are kept for less than a week", "Point-in-time recovery is switched off", "Readable by anyone without signing in", "Control endpoint is reachable from the internet", "Kubernetes secrets aren't encrypted".
      - Directory servers: "Hasn't signed in to the directory for over 90 days", "Disabled directory account is still part of the asset".
      - The asset as a whole: "A resource still exists, but the asset is decommissioned", "Every resource behind the asset has gone, but it isn't decommissioned".
    - The full sentence naming the server ("MPWXSCRIPT runs .NET 8, which stopped being supported on 10 November 2026.") is the description; where it was found is unchanged.
    - Open ones take the new title at the next read unless a person edited the title; fixed ones keep theirs. Grouping is unchanged.
    - A test fails if any Compass-check title carries a resource name.

    One difference from the task text, for Steve
    - An unsupported operating system reads "Operating system is out of support", not "Windows Server 2012 R2 is out of support". Every unsupported OS is already grouped as one issue, so a product name in the title would be wrong for some servers in the group; the description names the server and its OS. Splitting OS issues per product would be a small follow-up if you'd rather.
- id: 01M8WY6T6M4HR2B3BJT7V62178
  author: Steve Vine
  at: 2026-12-03T03:12:14.548306Z
  text: |-
    Pre-UAT: **Passed**, except two steps I **Couldn't check**: several servers grouped, and the resource checks (staging 89428eb1b, E2E Test Company, as E2E Admin A)

    - **Titles name the problem:** Vulnerabilities ▸ Register, grouped by issue, Source = Compass checks shows 2 issues: ".NET 8 is out of support" (VUL-79 on mpwxautomate) and "Python 3.9 is out of support" (VUL-26 on srv-rig-rocky). Neither title names a server or ends with a full stop. The old "srv-rig-rocky runs Python 3.9…" title was replaced; srv-rig-rocky's read at 02:50 / 03:10 brought in the new one.
    - **The server is in the description:** opening VUL-26, the title is "Python 3.9 is out of support", the description is "srv-rig-rocky runs Python 3.9, which stopped being supported on 31 October 2025.", and System and Hosts both read srv-rig-rocky. The Compass checks source was last seen 3 Dec 03:10. VUL-79 reads the same way. Its asset page's Needs attention also lists ".NET 8 is out of support".
    - **One out-of-support product on several servers: Couldn't check.** Each Compass-check issue in E2E Test Company is on one server only. Steve: look at production's .NET 8 (3 systems) after release, or staging's Test Company (MPUSASQLDS…), grouped by issue.
    - **A resource check (e.g. "Storage isn't encrypted at rest"): Couldn't check.** It needs a cloud connection, and E2E Test Company has none.
    - **A hand-edited title isn't overwritten: not tried.** Trying it would have meant editing a title I didn't create, and that edit can't be undone (the title would stay person-edited for good). The build's test covers it.

    For Steve (from the build comment, not a defect): an unsupported operating system reads "Operating system is out of support".

    Screenshots: ~/compass-uat/sprint-136/COM-2373/ (01-grouped-by-issue-compass-checks, 02-vul-26-description-names-server).
    Left in E2E Test Company: nothing.
assignee: steve
label:
- bug
priority: medium
task_status: review
---
**Independent** (wording only, no migration or API change; the same pattern as COM-2312). Found by Steve while testing production, 2 Dec.

## What happens now
On Vulnerabilities grouped by issue, an issue row reads e.g. **"MPWXSCRIPT.moneypenny.local runs .NET 8, which stopped being supported on 10 November 2026."** on 3 systems. The grouping is right (it's one issue across three servers), but the title is one server's sentence, so it names the wrong server for the other two.

COM-2312 fixed this for server-agent misconfigurations and custom server checks. Compass's **own checks** (the "Compass checks" source) still use the whole sentence, server name included, as the title:
- **Out of support:** "{server} runs {product}, which stopped being supported on {date}", and the operating-system version "…which {publisher} stopped supporting on…".
- **Every resource check:** "{what} {name} is not encrypted at rest", "…is reachable from the internet", "…does not block public access", "…accepts connections that are not encrypted", "Backups of {name} are kept for less than a week", "…can be read by anyone", "The control endpoint of {name}…", not signed in for 90 days, account disabled, "This asset is Decommissioned, but {name} still exists".

## What Steve wants
- The **title names the problem**, the same for every system that has it, e.g.:
  - ".NET 8 is out of support (ended 10 November 2026)"
  - "Windows Server 2012 R2 is out of support (Microsoft ended it 10 October 2023)"
  - "Storage not encrypted at rest", "Reachable from the internet", "Backups kept for less than a week"
- The **server or resource name and the full sentence** move to the description and where it was found, as COM-2312 did, so nothing is lost on the vulnerability itself.
- Open ones take the new title at the next read unless a person changed the title (COM-2312's rule). Closed ones keep theirs.
- Each issue still groups as it does now. Only the wording changes.

## Done when
- In E2E Test Company, grouped by issue, an out-of-support product on several servers reads as one problem title with no server name. Opening it shows each server, with the server named in each vulnerability's description.
- A resource check (e.g. not encrypted) reads the same way.
- A title a person edited by hand isn't overwritten.
- No Compass-check title contains a resource name (a test enforces it, as COM-2312's does).