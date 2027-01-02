---
id: 01MBB87AJHCQRRYYBKCY02NAJ8
created: 2027-01-02T13:08:02.769999Z
updated: 2027-01-02T13:08:04.862571Z
type: task
title: A cloud account's page says which account it is, whether Compass is connected to it, and what was found in it
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2854
sprint: svc4rgm
assignee: steve
label:
- improvement
priority: medium
task_status: backlog
---
## What's wrong

An asset an asset rule made for a cloud account says almost nothing about what it is. Its page shows the kind (Cloud account), a name, and when a scanner first and last reported it. It doesn't say which cloud, which account number, whether Compass is connected to that account, or what is in it.

Found on production with AST-503: the only way to tell it was an AWS account was to open its vulnerabilities and read their references.

## What it should do

On a cloud account's Overview, in Specification:

- **Provider**: AWS, Azure or Google Cloud.
- **Account number**: the AWS account number, Azure subscription ID or Google project ID.
- **Connected**: whether Compass reads the account through an integration. If it does: the connection's name and when it was last read. If not, "Not connected: Compass can't see what's in it", with a link to where it is connected for someone who can do that.
- **What's in it**: for a connected account, how many things discovery found there, by type (3 Kubernetes clusters, 31 servers…), one per line, each count opening Discovered filtered to that account.

Each value says where it came from, as on other Specifications. What nobody reports reads Not known. A person can enter the provider and account number by hand where no source gives them, and their entry wins.

An asset is tied to a connection only when the account number is the same, never by a similar name.

This is separate from COM-2853 (a panel per component on Systems, Applications and Datastores): what is in an account is filed under assets of its own, so the account counts it and links to it rather than listing it as components.

## Where (technical)

- `core/inventory_specification.py` `build()`: the scanned kinds (image, repository, cloud account; COM-2697) return only Last seen and First seen, with no tiles or rows.
- The account number: the connection holds it for connected accounts. Accounts a scanner reports often arrive by name only, and nothing keeps a number for them today. Some assets hold the ID as an alias (set by hand, 2 Jan).
- The Aikido "Issues in clouds" feed maps its target from `cloud_resource_name`, falling back to `cloud_name`, and reads `cloud_id` only to choose items. Check whether the service gives the provider and the real account number (perhaps from its list of clouds, as a follow-on read). If so, add general slots for them in the configuration language. No code that knows a service (ADR 0147 §9).
- Check too why package findings (Ubuntu packages, the Linux kernel) landed on the account and not on a machine: with no resource name, the target falls back to the account's name. If the service does name the machine elsewhere, that is a change to the feed's configuration. If it doesn't, leave it.
- Likely changes the API and adds fields, so on the chain.

## Done when

- A cloud account Compass is connected to shows its provider, account number, connection, last read and what was found in it by type, and each count opens exactly those.
- A cloud account Compass isn't connected to shows its provider and account number where known, and says it isn't connected.
- Connecting an account already in Inventory ties the two together by account number, without making a second asset.
- A provider or account number entered by hand shows as entered and isn't overwritten.
- Images and repositories look as they did.
