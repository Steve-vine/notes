---
id: 01M8WE8JHDHNP2AQ14SZ34Q00V
created: 2026-12-02T22:33:35.021093Z
updated: 2026-12-03T04:45:28.316671Z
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
- id: 01M8X3HGVW8DCZA1WCKHEK7QF1
  author: Steve Vine
  at: 2026-12-03T04:45:28.316524Z
  text: |-
    Pre-UAT: **Passed** for what can be done by hand. **Couldn't check** Polaris's proposals, "Tester's title" and "Apply the title standard". Staging 86be8f538, E2E Test Company, as E2E Admin A.

    **What I did:** uploaded a one-page made-up PDF in Vulnerabilities, Import, Pen-test report. The scope reads "COM-2388 pre-UAT title standard check: preuat-tidy-01.e2e.example (made up)". The import names itself "Pen test, 2 Dec 2026", since there's no field for a name. I added three findings by hand, all on "COM-2384 pre-UAT app server", and confirmed them.

    - **The standard as the title's hint:** passed. Add a finding and Edit the finding both show "Name the problem in sentence case, with no system, reference or full stop: "SNMP service is exposed"." (03-add-finding-form.png)
    - **References field:** passed. The finding cards show it:
      - PT-01 on "Weak and Obsolete SSL/TLS Protocols and Ciphers.", which I then edited to "SSL/TLS allows weak and obsolete protocols and ciphers";
      - PT-02 on "SNMP Service Exposed", left in Title Case on purpose;
      - PT-03 and CVE-2023-44487 on "Header Misconfigurations". The CVE, typed in References, moved into its CVEs. (04, 05)
    - **References carried to the vulnerabilities:** passed. Confirming recorded VUL-122/123/124 with references PT-01, PT-02, and PT-03 + CVE-2023-44487. They also appear in the CSV's Other references column.
    - **"Read with Polaris" now appears:** passed. It opens Polaris with "Read the pen-test report "Pen test, 2 Dec 2026" (…) for E2E Test Company, and propose its findings for me to check." in the prompt box. I didn't send it. (06)
    - **The "Title standard" panel on the confirmed report:** passed. It shows "Apply the title standard" with "Polaris proposes a title to the standard for each finding. You see each old title beside the new before anything changes, and a title someone edited by hand keeps its own." (07-confirmed.png)
    - **Polaris's proposed titles, the tester's heading kept as "Tester's title", and the Apply preview and apply:** Couldn't check, as they need Polaris's AI provider. A finding added by hand has no tester's title.

      Steve: on "Pen test, 2 Dec 2026", press Apply the title standard. The expected results:
      - "SNMP Service Exposed" (VUL-123) and "Header Misconfigurations" (VUL-124) are offered new titles;
      - VUL-122, whose finding title I changed before confirming, is handled correctly.

      Also read a real report with Polaris to see proposals titled to the standard, with the tester's heading shown as Tester's title.
    - Note: a title typed by hand is kept exactly as typed, trailing full stop included. Only Polaris's proposals are tidied.

    Screenshots and the PDF: ~/compass-uat/sprint-136/COM-2388/.

    Test data left:
    - pen-test import "Pen test, 2 Dec 2026" (confirmed, scope "COM-2388 pre-UAT …"), with its PDF kept as Confidential evidence;
    - VUL-122, VUL-123, VUL-124.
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