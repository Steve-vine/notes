---
id: 01M8WC3VZF15K5HHWJ8Y1DKR90
created: 2026-12-02T21:56:03.695305Z
updated: 2026-12-02T21:56:07.470999Z
type: task
title: Matching rules take a wildcard for repositories and container images (chinwag-v2/*, Api.LiveChat*), and can place cloud accounts and resources by name, so a few rules place a whole product's findings now and in future
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2382
sprint: s5b5ggc
assignee: steve
label:
- feature
priority: medium
task_status: backlog
---
**Likely on the chain**: the API's rule shape gains a cloud-resource match. The wildcard alone is matching logic only. Asked for by Steve while testing production, 2 Dec.

## What happens now
Aikido's three feeds read about 28,700 findings on 203 targets every six hours (62 container images, 113 repositories, 28 cloud accounts or subscriptions). Every one sits on Vulnerabilities ▸ Unmatched, because nothing places them. Matching rules (Settings ▸ Matching rules, or Save as a rule from Unmatched) can't do it in bulk:
- **Repository** and **container image** rules match **one exact name**. There's no wildcard, so the ten `chinwag-v2/…` images need ten rules, and the 113 repos need 113 rules.
- **Hostname** rules do take a wildcard (`*`), but they apply only to hosts and URLs.
- **Cloud targets** (kind "resource": Aikido's AWS accounts and Azure subscriptions such as "Production" and "Chinwag Sandbox") **can't be matched by any rule**. They can only be placed one at a time.
- So a new image or repo for a product already placed still lands in Unmatched until someone places it by hand.

## What Steve wants
- **Wildcards for repository and image rules**, like the hostname rule: `*` stands for anything, and capitals don't matter.
  - Examples: image `chinwag-v2/*` and `mp-chinwag-*` → Chinwag; repository `Api.LiveChat*` → LiveChat; repository `Android.App.*` → Mobile apps.
  - An exact name still works as today. An image rule still covers every tag.
- **A cloud rule**: "Cloud account or resource matches" a name pattern (e.g. `Chinwag*`, `* Sandbox`), for the "resource" targets that cloud scanners and Collection feeds report. It's optionally limited to one source, as other rules are.
- **The window explains the pattern** for each kind and **shows what the rule would place before it's saved**, as today: how many targets and findings, and their names.
- **Order still decides.** Rules are tried in order and the first match wins, so a specific rule (`chinwag-v2/billing-api` → Billing) placed above a broad one (`chinwag-v2/*` → Chinwag) takes precedence. Saving a broad rule says how many targets an earlier rule already takes.
- **A rule never moves what is already on a system**, as today.
- **A new target that matches is placed at the next read**, so new images and repos stop landing in Unmatched.
- **Polaris:** its matching-rule tools (save, preview) accept the wildcard and the cloud rule.
- No rule may name a particular service in code (ADR 0147 §9). This is about target kinds, not Aikido.

## Done when
- In E2E Test Company, with Collection or scanner targets on Unmatched:
  - an image rule `prefix/*` previews and then places every matching image, of any tag;
  - a repository rule `Api.*` does the same for repositories;
  - a cloud rule places cloud account targets.
- A specific rule above a broad one wins.
- A new matching target arriving at the next read is placed without anyone touching it.
- Existing exact-name rules behave as before.
- Polaris can preview and save each kind.