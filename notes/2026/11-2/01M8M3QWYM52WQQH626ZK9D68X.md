---
id: 01M8M3QWYM52WQQH626ZK9D68X
created: 2026-11-29T16:55:47.412214Z
updated: 2026-11-29T18:02:53.331362Z
type: task
title: Add with Polaris hides a password in what a person types, rather than refusing the whole description
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2283
sprint: stm49ky
comments:
- id: 01M8M7JQ8TPRGG3WHAJEVJG110
  author: Steve Vine
  at: 2026-11-29T18:02:52.058182Z
  text: |-
    Built and merged: PR #2286 (main 1f075bba1); on staging since 5d9439397.

    What changes: Add with Polaris ▸ Server no longer refuses a description with a password in it. The word after "password" (or passwd, pwd, passphrase, secret — with ":", "=" or "is"), and any word shaped like a key, become "(hidden)" before anything is kept or sent; the rest goes to Polaris as before. Only the hidden text is kept on the job. The draft's notes start with "Compass hid a password or key in what you typed before Polaris saw it, and didn't keep it. Enter the login and its password on screen after saving." It errs towards hiding ("the password is in 1Password" → "the password is (hidden) 1Password"), which costs nothing.

    Checked on staging (5d9439397): **Passed.** "our CRM database at sqlserver-test, CRM_TEST, login compass_reader password Tr0ub4dor&3" drafted the integration (sqlserver-test.compass.svc.cluster.local:1433, CRM_TEST); the job kept "…password (hidden)", the password appears nowhere in the job or draft, and the hidden note is first in the draft's notes.
assignee: steve
label:
- improvement
priority: low
task_status: review
---
**Independent** (follows COM-2263). Steve, 29 Nov 2026.

## What's wrong
Add with Polaris ▸ Server refuses any description that mentions a password or looks like a key, even a harmless one ("the login's password is in 1Password"), so the person has to start again.

## What changes
- A password, key or token in what the person types is hidden before anything reaches Polaris ("(hidden)"), and the rest goes on: Polaris still drafts the integration from the address and database.
- The screen says it hid something and that the password is entered on screen after saving, never told to Polaris.
- Nothing hidden is kept: not in the draft, the job, or the activity log.

**Done when:** on staging, "our CRM database at sqlserver-test, CRM_TEST, login compass_reader password Tr0ub4dor&3" drafts the integration, the draft and the job hold "(hidden)" in place of the password, and the screen says so.