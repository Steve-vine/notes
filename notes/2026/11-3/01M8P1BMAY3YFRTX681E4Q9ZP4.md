---
id: 01M8P1BMAY3YFRTX681E4Q9ZP4
created: 2026-11-30T10:52:37.086391Z
updated: 2026-11-30T11:25:30.728216Z
type: memo
title: CRM - Single Points of Failure
trashed: 2026-11-30T15:58:57.600242Z
company:
- moneypenny
scope:
- work
---
### HubSpot
Hosted in AWS
Proprietry mail service
SMS Via Marketplace
Logon via Entra

* Use marketplace integrations for SMS
* If possible ensure that the CRM is not hosted in key regions

How does the mail system work (region)
Can we create a breakglass account

They host their own mail relays so that mitigates against an email failure affecting both Moneypenny internal email services and the CRM simultaneously.
An email issue like the one from a couple of weeks ago which affected clients could be mitigated by using SMS via marketplace add-on’s. Although this is dependent on having the client contact data.
The last common factor is that they use AWS for hosting HubSpot as we do for Kora, AI Receptionist and Integrations so a regional AWS outage causing those services to go down would also affect the CRM and our ability to tell clients. We can mitigate that by asking them to host the CRM instance in a different region. We use London (eu-west-2) in the UK and N. Virginia (us-east-1) in the US, if they can avoid those two regions, that would ​give us a high level of resilience in the CRM system.