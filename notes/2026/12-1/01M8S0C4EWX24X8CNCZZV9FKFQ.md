---
id: 01M8S0C4EWX24X8CNCZZV9FKFQ
created: 2026-12-01T14:33:08.316536Z
updated: 2026-12-02T01:16:47.24611Z
type: task
title: Compass notices when osquery publishes a newer version than the one it names, and raises an action to adopt it, with the release notes and whether it fixes anything security-related
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2344
sprint: s5b5ggc
blocked_by:
- 01M8RYES1VTQP7AZFBV1RF716A
comments:
- id: 01M8SQ8PG9ZFN9PGNTAAAYVKX7
  author: Steve Vine
  at: 2026-12-01T21:13:12.969098Z
  text: |-
    Built and merged: PR #2354 (7ce501551 on main). Migration 0988_osquery_release_check (after 0987): the daily check's state and the adopt-osquery actions.

    What people now see:
    - **Once a day** Compass looks at osquery's published releases, ignoring pre-releases and drafts. It only looks where a company has switched the server agent on.
    - When a release is newer than the version Compass installs, an **action** appears for whoever manages integrations: "osquery 5.25.0 is available (Compass installs 5.24.1) · released 28 Nov 2026". It opens Admin ▸ Integrations ▸ Server agent ▸ Configure, which links to the release notes.
    - If the release notes mention security fixes, a CVE or a vulnerability, the action adds "includes security fixes" and is **high priority**: emailed straight away and due in a week. Otherwise it goes in the daily digest and is due in a month. Both periods can be changed on Admin ▸ Actions.
    - There's only ever **one action**: a later release moves the open action to the newest version. A security flag carries forward, because the later version brings the earlier fixes.
    - **Dismiss…** with a reason clears it; only a later release raises a new one. The action closes itself when a Compass release installs that version or later.
    - Configure has a new **osquery versions** panel: the version Compass installs, the newest available (date, notes, a security badge), when Compass last checked, the open action with Dismiss, and the last dismissal with its reason.
    - A check that can't reach the releases raises nothing and retries next day. After three failed days the panel says "Couldn't check for new osquery versions since …".
    - Compass never upgrades anything itself.

    Decisions:
    - Actions have no priority field, so there are two action types under the Type "osquery" ("Adopt (security fixes)" 7 days, emailed at once; "Adopt the new version" 30 days, digest).
    - The action is owned by the integrations team, with no single owner.
    - ADR 0187 has an Amended block after §1.

    For pre-UAT: point the check at a test list by copying a JSON file in GitHub's release format into the worker pod (kubectl cp), then run `python -m compass_api.cli check-osquery-releases --from <file.json>`. Reading GitHub live was only tested with a mocked response.
- id: 01M8T56P8ERFXFGXE9XZAVHQB9
  author: Steve Vine
  at: 2026-12-02T01:16:47.245812Z
  text: |-
    Pre-UAT: **Couldn't check**, except the osquery versions panel (staging 958a8994e, E2E Admin A).

    - **The osquery versions panel: Passed as it stands.** Admin ▸ Integrations ▸ Server agent ▸ Configure has the panel. It reads "Compass installs osquery 5.24.1 · a newer one is adopted in a Compass release, never by itself", then "Compass hasn't read osquery's published releases yet. It looks once a day." and "Not checked yet" (about 45 minutes after the deploy).
    - **The action steps: Couldn't check.** Those are a newer release raising one action, a CVE marking it as including security fixes, a pre-release raising nothing, a second release updating the open action, Dismiss with a reason, and a failed check raising nothing. I didn't run the CLI check with a test list. Besides needing kubectl exec/cp in the worker, any newer release would raise a real action for the integrations team, and on staging that's real mail (a security one is emailed at once, the other goes in the daily digest). Steve should run it, or say it's fine to email the team, or point it at a company with nobody real on the integrations team.
    - **Worth a look tomorrow:** whether the panel shows a last-checked date and the newest version (5.24.1 or later) once the first daily check has run.

    Screenshot: ~/compass-uat/sprint-136/COM-2344/
assignee: steve
label:
- feature
priority: low
task_status: review
---
**On the chain** (a daily check that remembers the newest release it has seen, and a new kind of action: a migration). Follows COM-2343, which makes moving to a new osquery a Compass release followed by Automox, with no script editing. Steve, 1 Dec, testing production.

## Why
Compass chooses the osquery version only in a release (ADR 0187 §1), and nothing tells anyone a newer osquery exists. Today it's noticed only if someone happens to look. The step that starts an upgrade should come to the person, like every other piece of work in Compass.

## What people see
- **Once a day**, Compass checks osquery's published releases. Pre-releases and drafts are ignored.
- When a release is **newer than the version Compass names**, an **action** appears for whoever manages the server agent: "osquery 5.25.0 is available (Compass installs 5.24.1)". It links to the release notes and gives the release date.
  - If the release notes mention security fixes or CVEs, the action says so ("includes security fixes") and is raised as high priority. Otherwise it's normal priority.
  - **One action per newer version**, never repeated. If a later release arrives while one is open, the open action moves to the newest version rather than adding another.
  - The action can be **dismissed with a reason** ("skipping 5.25.0, waiting for 5.25.1"). A later release raises a new one.
  - When a Compass release adopts that version or a later one, the action closes itself.
- The **Agent settings page** shows the version Compass installs and the newest osquery available, with the date Compass last checked.
- If the check can't reach osquery's releases, it tries again the next day. After three failed days, the Agent settings page says "Couldn't check for new osquery versions since …". No action is raised for a failed check.
- Steve then asks for the version to be adopted (a Compass task, as COM-2343 describes). Compass never upgrades itself.
- Separately, **osquery itself** can be on the Software register (it shows as discovered software on every agent server), and the Security Feed then reports any vulnerability in osquery like any other software. This task doesn't change that.

**Done when:** on staging, as E2E Admin A in E2E Test Company, with the check pointed at a test list of releases: a newer release raises one action with the version, date and link; a release mentioning a CVE is marked as including security fixes; a pre-release raises nothing; a second newer release updates the open action rather than adding one; dismissing with a reason clears it until a later release; the Agent settings page shows the version Compass installs, the newest available and the last check; and a failed check raises no action.