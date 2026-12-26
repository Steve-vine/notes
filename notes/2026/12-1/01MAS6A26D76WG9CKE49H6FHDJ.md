---
id: 01MAS6A26D76WG9CKE49H6FHDJ
created: 2026-12-26T12:48:15.565978Z
updated: 2026-12-26T15:04:27.496464Z
type: task
title: A software map rule can leave out a Linux distribution's own packages
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2730
sprint: shmmcvn
assignee: steve
priority: medium
task_status: active
---
Found 26 Dec on Moneypenny production (batch 4). The title "Python", publisher Python Software Foundation, comes both from Windows installers on laptops and servers (3.13.9150.0) and from Linux servers' own packages: Amazon Linux 2023's python3.9 (3.9.25) on the EKS nodes, and Ubuntu's 3.12.3-0ubuntu2.1 / 3.14.3-0ubuntu2. The distributions patch and support their packages on their own terms. A rule mapping "Python" to upstream Python (SMR-347) took both, so the production EKS clusters read "Out of support: Python 3.6 (SFT-91)" and the Linux packages would be judged against upstream Python's advisories rather than the distribution's fixes. SMR-347 was withdrawn; the Windows installs of Python are unmapped until a rule can tell them apart.

**Done when:**
- A software map rule can say it covers only installs on Windows, macOS or Linux (beside the existing computers / phones choice), shown in its words ("title is Python, on Windows").
- The preview and the approval count only the installs it covers; installs it leaves out stay as they were.
- Polaris can propose such a rule.
- Tested against real Postgres: one title on a Windows laptop and a Linux server, a Windows-only rule maps the laptop's and leaves the server's.

On the chain if the rule's stored form changes (likely: API change).