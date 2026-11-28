---
id: 01M8HMWQC4NT5KS3HHD9N4MWX0
created: 2026-11-28T17:57:48.036516Z
updated: 2026-11-28T18:49:04.569329Z
type: task
title: 'Scripting polish from pre-UAT: wording written for SQL on Web/API and generator screens, New script opening scrolled past its heading, selected text in dark mode, and two Event log details'
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2243
sprint: s09wwd3
comments:
- id: 01M8HQTK3PWJS2ABWBYR6G00G6
  author: Steve Vine
  at: 2026-11-28T18:49:03.86195Z
  text: |-
    Done in PR #2253 (merged). Five of the six:
    1. A Web/API action integration's page says Test connection "signs in from Compass's worker and makes the test request". What it holds is called a token or a key, depending on its sign-in, not a password: under "Signs in as" and under Delete. SQL Server ones are unchanged.
    2. On a script's page, inputs read $DisplayName for PowerShell and inputs["DisplayName"] for Python. SQL keeps @DisplayName.
    3. A SQL Server Collection integration's account form asks when the password expires and for a login that can only read. Its "Serves several companies" note no longer talks about repositories.
    5. The script editor's selection is a stronger mix of the primary colour, so selected text reads in dark mode.
    6. In the Event log, a script run's entry links to that run on the script's Runs tab, and a retry's Info entry names whoever pressed Retry.

    **4 (New script opening scrolled): not changed.** It isn't caused by the script editor. Compass's scroll restoration puts back a saved scroll position for up to two seconds after a page opens. On a full page load in a tab that already has one saved, it put back the position from an earlier page. A link opened in a new tab (such as Polaris's draft link from Copilot) starts with nothing saved and opens at the top. It shows in the test browser because every page there is opened as a full load in the same tab.
assignee: steve
label:
- bug
priority: low
task_status: review
---
**Small defects from the sprint 132 pre-UAT pass.** Independent: no migration, no API change.

1. **A Web/API action integration's page talks like a database.** Test connection "reads which login, database and server it reached", and its token is called a "password" ("password set…", "Deletes … and its password"). It should say what it does for a web service: "signs in and makes the test request", "token set…". (COM-2227)
2. **A PowerShell or Python script's inputs are shown as `@DisplayName`**, the SQL form, on the script's page. They should read `$DisplayName` for PowerShell and `inputs["DisplayName"]` for Python, as Preview already does. (COM-2231/2232)
3. **A SQL Server Collection integration's account form talks about keys:** "Key expires on", "Use a read-only key", and "Serves several companies: its repositories, containers or scans…". For a login it should say password, and the several-companies note should say what a database's parts are. (COM-2228)
4. **New script (and a Polaris draft opened from its link) opens scrolled about 100 pixels down**, hiding the page heading and the "Drafted by Polaris…" note. Pages without the script editor open at the top. (COM-2237/2195)
5. **In dark mode, selected text in the script editor is hard to read**: the selection colour is pale, and the light text on it is faint. (COM-2224)
6. **Event log:** a retry's Info entry says it was caused by "Compass" when a person pressed Retry; and a script run entry links to the script rather than to that run. (COM-2235)

**Done when:** on staging, each of the six reads or behaves as described above.