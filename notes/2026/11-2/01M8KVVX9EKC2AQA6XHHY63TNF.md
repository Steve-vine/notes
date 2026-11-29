---
id: 01M8KVVX9EKC2AQA6XHHY63TNF
created: 2026-11-29T14:38:10.2229Z
updated: 2026-11-29T15:16:43.246972Z
type: task
title: 'Scripting phase 3 polish from pre-UAT: a SQL check says what it selects, and a server''s "Signs in as" reads naturally'
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2274
sprint: stm49ky
comments:
- id: 01M8KY2EJPV08R97TFVA7PTGF7
  author: Steve Vine
  at: 2026-11-29T15:16:41.686495Z
  text: |-
    Built and merged: PR #2274 (main aa4b0abf0).
    1. A collected check reading a SQL Server database now says what it selects: CHC-16's read reads "E2E test CRM database (read, UAT 132): SELECT Id AS UserId, SignInName AS SignInName, DisplayName AS DisplayName, CreatedAt AS CreatedAt FROM dbo.Users" (was "…: GET None"), on the check and in Polaris's tools. Web service reads are unchanged.
    2. The server sign-ins are labelled "Windows account" and "SSH key for": the Linux test server's page reads "Signs in as: SSH key for compass · private key set …".

    Checked on staging (aa4b0abf0): **Passed** — both as above.
assignee: steve
label:
- bug
priority: low
task_status: review
---
**Independent.** Found in sprint 134's pre-UAT on staging (e7116a0b9), 29 Nov 2026.

## What's wrong
1. A collected check that reads a SQL Server database describes its read as "E2E test CRM database (read, UAT 132): GET None" (an HTTP request with no path), on the check's details and in what Polaris's tools read back. It should say what it selects. Found on CHC-16 (COM-2260's check); from COM-2228.
2. An action integration's "Signs in as" reads "User name and private key compass · private key set…" for a Linux server, and would read "Windows account and password CORP\svc-compass" for a Windows one. It should read like the SQL one ("SQL login compass_svc").

## What changes
1. A SQL read is described as "<integration>: SELECT …" (its statement).
2. The sign-ins are labelled "Windows account" and "SSH key for", so the line reads "Windows account CORP\svc-compass · password set …" and "SSH key for compass · private key set …".

**Done when:** on staging, CHC-16's details show its SELECT, and the Linux test server's page reads "SSH key for compass".