---
id: 01M8WE8JHDHNP2AQ14SZ34Q00V
created: 2026-12-02T22:33:35.021093Z
updated: 2026-12-02T22:33:44.872007Z
type: task
title: 'Vulnerability titles (4 of 4): pen-test findings Polaris proposes from a report are titled to the standard, with the tester''s heading kept as the source''s title'
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2388
sprint: s5b5ggc
blocked_by:
- 01M8WE8C9DKV5P7A7EW7F4MH2A
assignee: steve
label:
- improvement
priority: low
task_status: backlog
---
**Stacked on task 3.** Pen-test titles today are the tester's headings in Title Case, e.g. "Weak and Obsolete SSL/TLS Protocols and Ciphers", "SNMP Service Exposed", "Header Misconfigurations".

## What changes
- When Polaris **proposes findings from a pen-test report**, each proposal's title follows the standard (COM-2385):
  - names the problem, in sentence case, with no system, reference or full stop;
  - e.g. "SSL/TLS allows weak and obsolete protocols and ciphers", "SNMP service is exposed", "Security headers are missing or misconfigured".
- The **tester's heading** is kept as the source's title. The tester's finding reference (and any CVE) goes in references.
- The person reviewing the proposals still sees and can change the title before keeping it, as today.
- **Existing pen-test vulnerabilities** aren't retitled: they came from a person's review. A one-off "Apply the title standard" action on a pen-test import, previewed first, can retitle that import's untouched ones if Steve wants it.
- Recording a finding by hand (add a pen-test finding) shows the standard as the title field's hint.

## Done when
- Proposing findings from a report in E2E Test Company gives titles to the standard, with the tester's headings and refs kept.
- The optional retitle previews and applies only to titles nobody edited.