---
id: 01M95E0FVQW818BSK1AVAPQ62X
created: 2026-12-06T10:22:20.023495Z
updated: 2026-12-06T10:48:23.881585Z
type: task
title: Secrets ▸ Discovered only suggests "looks like SEC-n" when something distinctive matches, not one generic word such as "access", "credentials" or "agent"
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2463
sprint: s5b5ggc
comments:
- id: 01M95FG6C1YZ718TX222G1KTMR
  author: Steve Vine
  at: 2026-12-06T10:48:23.169584Z
  text: |-
    Built and merged: PR #2460 (squash 747dbf07f). No migration, no API change. Every check green first time.

    What people now see on Secrets ▸ Discovered:
    - A stored copy is suggested as "looks like SEC-n" by its name only when the two share a distinctive word: a product, vendor or system name (Cloudflare, GitHub, SendGrid…).
    - One generic word in common no longer counts (access, credentials, creds, agent, password, connection, user, account, server, service, config, staging, test, dev and the like). So huggingface-access-token, deepgram-credentials and production-datadog-agent no longer suggest SEC-18, SEC-6 or SEC-11.
    - A word most of the company's register shares doesn't count either ("Compass", which is in many of Moneypenny's secret names).
    - Genuine matches still suggest: production-cloudflare-zonedns → the Cloudflare secret, compass-github-creds → "GitHub … Compass's key", sendgrid-api-key → SendGrid, datadog-api-key → a Datadog secret.
    - When two secrets match equally, the one whose vendor or system shares the word wins.
    - Unchanged: the timing rule, tags, pairings someone said no to, and the screen wording. Polaris shows the same suggestions as the screen.

    Decisions for Steve:
    - A word counts as common when it's in 3 or more of the company's secrets and in more than a quarter of them, so small registers keep their words distinctive.
    - Beyond the task's examples, the generic-word list also has admin, server, code, login, private, public, readonly, ro, pwd, passwd and stage. Worth a look if any real match goes missing.
    - ADR 0141 §7 has a dated amendment.

    Couldn't check: that the three wrong suggestions have gone from Moneypenny's Discovered. That's on production after a release. Staging has no real stored copies, so pre-UAT can only confirm nothing broke.
assignee: steve
label:
- bug
priority: low
task_status: review
---
**From production v0.36.0, 6 Dec (Steve)**, after Azure Key Vault and AWS Secrets Manager were first read for Moneypenny (147 stored copies).

## What happens
Secrets ▸ Discovered suggests a registered secret for some copies on the strength of one common word:
- `huggingface-access-token` (Azure Key Vault) → **SEC-18** "Production: Compass's AWS access key". Shared word: "access".
- `deepgram-credentials` (AWS) → **SEC-6** "SendGrid Production: Compass's mail sending credentials". Shared word: "credentials".
- `production-datadog-agent` (AWS) → **SEC-11** "Compass's server agent joining code". Shared word: "agent".

Each is plainly wrong. Someone clicking through Discovered could attach the wrong copy, and the register would then "prove" a rotation that never happened.

## Why (core/secrets/linking.py → `suggestions`)
- Score = shared words ÷ the copy's words, after `_NOISE` (key, secret, api, token, prod, production, live, the…), and `_MATCH = 0.5`.
- A two-word copy name therefore matches on one shared word, however common. "huggingface access" vs SEC-18's words {compass, aws, access} gives 1/2 = 0.5.
- The words compared also include the secret's systems and vendor, which widens the net further.

## Fix
A name match needs a **distinctive** word in common, e.g. a product or vendor name ("huggingface", "deepgram", "cloudflare", "github"), not a generic one.
- Weight words by how rare they are across the company's secrets and copies (IDF-style), or keep a generic-word list. For example: access, credential(s), creds, agent, password, pass, connection, string, conn, config, settings, client, user, account, service, app, auth, cert, certificate, ssh, rw, read, write, env, staging, test, dev.
- **Require more than 0.5** when the only shared words are generic: a generic-only overlap never suggests.
- **Keep:** the timing rule (changed within a day of a recorded rotation, 0.9), the tag rule, and "said no" dismissals.
- Prefer a vendor or system word match ("cloudflare" ↔ the Cloudflare vendor) over a word from the secret's own wording.
- No new data. Screen wording is unchanged ("its name is close to this secret's").

## Done when
- Unit tests:
  - `huggingface-access-token`, `deepgram-credentials` and `production-datadog-agent` suggest nothing against secrets named like SEC-18, SEC-6 and SEC-11;
  - `production-cloudflare-zonedns` still suggests a "Cloudflare" secret;
  - `compass-github-creds` still suggests "GitHub … Compass's key";
  - the timing rule still suggests regardless of name.
- On production after a release, the three wrong suggestions above are gone from Moneypenny's Discovered.

Independent (no migration, no API change).