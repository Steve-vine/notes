---
id: 01M8WE8JHDHNP2AQ14SZ34Q00V
created: 2026-12-02T22:33:35.021093Z
updated: 2026-12-03T03:06:41.749289Z
type: task
title: 'Vulnerability titles (4 of 4): pen-test findings Polaris proposes from a report are titled to the standard, with the tester''s heading kept as the source''s title'
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2388
sprint: s5b5ggc
blocked_by:
- 01M8WE8C9DKV5P7A7EW7F4MH2A
comments:
- id: 01M8WXWM6TBDRMZ6HZVH716E0P
  author: Steve Vine
  at: 2026-12-03T03:06:40.730017Z
  text: |-
    Merged to main, 3 Dec ~03:00 GMT: PR #2400. Migration 0995_pentest_finding_titles adds three fields to pen-test findings: the tester's title, references and a proposed title. The API changes.
    What you now see:
    - When Polaris proposes findings from a pen-test report, each title names the problem in sentence case, with no system, reference or full stop ("SSL/TLS allows weak and obsolete protocols and ciphers", "SNMP service is exposed"). Compass also takes a reference off the front and drops a trailing full stop.
    - The tester's own heading is kept. It shows on the finding as "Tester's title" when it differs, and becomes the vulnerability's "Source's title" once confirmed.
    - The tester's finding reference (and any CVE given as one) goes in references, shown on the finding beside its CVEs and carried to the vulnerabilities.
    - You can still change the title before confirming. Adding or editing a finding by hand shows the standard as the title's hint, and there's a References field.
    - On a confirmed report, a new "Title standard" panel (when Polaris is on) has "Apply the title standard". Polaris proposes a title for each finding. The page shows old (struck through) beside new, which vulnerabilities it would retitle, and which keep their title because someone edited it. You apply the ticked ones or discard them all.
    - Fix found on the way: "Read with Polaris" on the pen-test import page never appeared. It now opens Polaris with the request ready to send.
    Worth checking:
    - Applying the standard also retitles untouched closed vulnerabilities, since it's a deliberate, previewed action. Say if closed ones should be left alone.
    - Polaris's actual wording can't be checked on staging without its AI provider. Please read a report with Polaris and try "Apply the title standard" on a confirmed report.
assignee: steve
label:
- improvement
priority: low
task_status: review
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