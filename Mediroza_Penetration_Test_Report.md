# Mediroza General Hospital — Web Application Penetration Test

**CONFIDENTIAL | NETWORKWALKS | Batch B083 / Week 4**  

**Prepared for:** Busola Etim (as named in supplied presentation)  

**Report date:** 28 November 2026 | **Version:** 1.0  

**Target:** medirozahospital.com | **Engagement:** Five-day external black-box educational assessment

## 1. Executive summary

The five-day external black-box educational assessment of Mediroza General Hospital identified material confidentiality weaknesses in the patient portal and administrative data handling. The submitted evidence shows three patient reports rendered, a database syntax error, and a legacy SQL backup containing 30 staff and 10 shareholder records. Reported authentication bypass and download response details are corroborated by screenshots, but not independently verified from raw HTTP traffic. Immediate containment is recommended for the backup and login mechanism; report authorization and document protection require urgent review.

**Overall risk: Critical (provisional).** Eight entries: 2 Critical, 3 High, 2 Medium, 1 Low. Seven are inherited, F-08 is newly separated; three entries are source-only or not independently demonstrated. Ratings are priorities, not verified CVSS calculations.

## 2. Scope and methodology

Reviewed the brief and submitted evidence; assessed entry points and reported authentication behavior; reviewed the portal and three downloaded document screenshots; assessed document password recovery outcomes and tooling limitations; parsed the supplied SQL backup offline; validated record counts and aggregate payroll/share totals; mapped findings, risk, remediation and retest criteria. Tools evidenced: browser, Networkwalks hash/password tools, Johnny, Hashcat, Kali Linux, local SQL viewer; qpdf is reported in the prior deck but its logs were not supplied.

The brief authorizes testing of the target domain in a controlled educational environment only; no social engineering, denial of service, or off-target testing. The five-day duration is the assignment window, not a verified start/end timestamp. Evidence filenames indicate 26–27 November 2026. No live testing or independent traffic replay was performed for this report. Original HTTP captures, source code, original PDFs, qpdf logs and independent two-account tests were not supplied. The existing deck cites an earlier technical report by Ishanya Jha; that report was not independently available. Its seven findings and numeric ratings are attributed to the supplied deck, not presented as independently reproduced results. The supplied screenshots and SQL backup strengthen the evidence; the locally generated GUI is a visualization, not a live database. All ratings are provisional; no CVSS vectors were provided. F-08 is added as a separate qualitative finding. The source header date is 27 August 2019, although some joining dates are later; do not treat the dump as a verified historical or current production snapshot.

## 3. Milestone results

| Milestone | Objective | Evidence and outcome | References |
|---|---|---|---|
| M1 | Retrieve three confidential PDFs | Three portal entries and three opened documents; download sizes/HTTP status reported by prior deck. Raw PDFs/captures absent. | E02–E04, E07–E09 |
| M2 | Recover contents of all three PDFs | Three rendered reports; two visible recovery successes; third specific recovery transcript absent. | E04–E12 |
| M3 | Find staff salaries and shareholder details | SQL backup supplied and parsed; 30 staff and 10 shareholders; local GUI views. | E13–E16 |
| M4 | Professional report | This report, slide deck and Markdown; instructor acceptance pending. | Deliverables |



### Administrative data summary

30 staff | ZAR 2,027,000 monthly payroll | ZAR 19,000–160,000 range | ZAR 67,566.67 mean. 10 shareholders | 1,000,000 shares | 100% ownership; 880,000 ordinary and 120,000 preferential shares. The SQL artifact has been analyzed offline. Individual salaries, names and clinical contents are withheld from this distribution; use original evidence only in restricted authorized channels.

## 4. Risk register

| ID | Finding | Severity | Source CVSS v3.1 | Evidence status |
|---|---|---|---|---|
| F-03 | SQL injection / reported authentication bypass | Critical | 9.8 | Corroborated; raw traffic missing |
| F-02 | Publicly accessible HR database backup | Critical | 9.4 | Artifact and screenshots supplied |
| F-05 | Patient report access-control weakness | High | 8.1 | Report retrieval corroborated; IDOR unverified |
| F-08 | Weak PDF password protection and legacy encryption | High | Not scored | Opened reports shown; two recovery successes visible |
| F-01 | Directory indexing | High | 7.5 | Source-reported; not directly evidenced |
| F-04 | Verbose database error disclosure | Medium | 5.3 | Screenshot supplied |
| F-07 | Error-log metadata disclosure | Medium | 5.3 | Source-reported; not directly evidenced |
| F-06 | Predictable report identifiers | Low | 3.1 | Source-reported; mapping not demonstrated |



### Risk rating approach

Critical: urgent systemic confidentiality or authentication exposure; High: significant security control failure or exposure; Medium: supporting information disclosure; Low: limited independent impact. Existing numeric CVSS values are quoted only as source-reported; without vectors they cannot be recalculated or verified.

## 5. Detailed findings and proof of exploitation

### F-03 — SQL injection / reported authentication bypass

**Severity:** Critical | **Source CVSS:** 9.8 | **CWE:** CWE-89  

**Status:** Corroborated; raw traffic missing  

**Affected component:** Patient portal login

**Observation:** The login page displays a database syntax warning after malformed input. The existing deliverable reports that invalid credentials returned HTTP 200 (2,281 bytes), whereas the altered request returned HTTP 302 to the patient portal. The supplied screenshots show the login test and a portal listing three reports, but do not independently establish the request/session transition.

**Impact:** A bypass of credential verification could expose patient records and protected functionality. No database modification, administrative takeover or server execution was demonstrated.

**Rating justification:** Critical priority is justified by reported unauthenticated access to sensitive clinical records; the exact exploitability and CVSS vector remain unverified.

**Remediation:** Use parameterized queries throughout authentication; verify password hashes separately; regenerate the session after successful login; centralize authentication and deny access on failure.

**Retest:** Invalid and malformed login inputs must not create authenticated sessions; verify that protected routes reject unauthenticated requests.

**Evidence:** E01, E02, E03



### F-02 — Publicly accessible HR database backup

**Severity:** Critical | **Source CVSS:** 9.4 | **CWE:** CWE-552  

**Status:** Artifact and screenshots supplied  

**Affected component:** Legacy web directory / SQL backup

**Observation:** Browser screenshots show a database dump in a legacy web directory. The supplied SQL contains complete staff and shareholder tables. Local viewer screenshots summarize both datasets. The dump includes staff identity, contact, national ID, employment and compensation fields.

**Impact:** Exposure of 30 staff and 10 shareholder records permits disclosure of confidential payroll, ownership and personal data, with potential fraud, phishing and privacy consequences. Current production accuracy is not established.

**Rating justification:** Critical business priority is assigned due to the breadth and sensitivity of the exposed records and reported public access; the inherited numeric score is not independently validated.

**Remediation:** Remove the backup from public storage immediately; restrict backups to encrypted, access-controlled storage outside web roots; review historical access logs and cached copies; scan deployments for exposed artifacts.

**Retest:** Verify the removed artifact and equivalent backups cannot be fetched externally, including through alternate origins or caches, and that deployment checks block recurrence.

**Evidence:** E13, E14, E15, E16



### F-05 — Patient report access-control weakness

**Severity:** High | **Source CVSS:** 8.1 | **CWE:** CWE-639 (reported)  

**Status:** Report retrieval corroborated; IDOR unverified  

**Affected component:** Patient portal / report downloads

**Observation:** The portal screenshot lists three distinct patient reports, and the supplied screenshots show three opened documents. The prior report records HTTP 200 downloads of 3,657, 3,611 and 3,735 bytes. No separate legitimate-user ownership comparison or raw request capture is supplied.

**Impact:** Following the reported login bypass, multiple confidential reports were accessible. A distinct cross-patient object authorization flaw is plausible but not independently demonstrated.

**Rating justification:** High confidentiality impact; assessment is provisional until separate ownership testing establishes whether this is an independent vulnerability or a consequence of F-03.

**Remediation:** Require a valid authenticated session and enforce patient-to-report ownership on every download; deny by default; audit access; avoid exposing direct storage URLs.

**Retest:** Use two authorized test accounts and synthetic reports to confirm anonymous and cross-account requests are denied; ensure authorized owners can download only their records.

**Evidence:** E03, E07, E08, E09



### F-08 — Weak PDF password protection and legacy encryption

**Severity:** High | **Source CVSS:** Not scored | **CWE:** CWE-326 / CWE-521 (proposed)  

**Status:** Opened reports shown; two recovery successes visible  

**Affected component:** Downloaded patient PDF documents

**Observation:** The screenshots show a password prompt, a PDF analysis result with V2/R3 and 128-bit encryption, two successful recovery tool outputs, and all three readable reports. The source states all three passwords were recovered and qpdf checks passed; original PDFs, full tool logs and individual recovery transcript for report 02 are not supplied. Johnny and a Kali Hashcat attempt did not establish recovery; the latter failed due to memory constraints.

**Impact:** Offline password recovery undermines document confidentiality once an unauthorized party obtains a copy. This is evidence of weak password-based protection, not a demonstrated cryptographic break of the cipher itself.

**Rating justification:** High risk in the demonstrated clinical disclosure chain; the isolated severity may be lower where download authorization is effective. New qualitative finding, no CVSS vector assigned.

**Remediation:** Prefer authenticated delivery over PDF passwords alone; use approved modern encryption and strong unique randomly generated secrets where encryption is required; deliver secrets separately; reissue affected documents as appropriate.

**Retest:** Validate newly issued synthetic reports use the approved encryption profile and unique high-entropy secrets; ensure access controls remain effective independently of document encryption.

**Evidence:** E04, E05, E06, E07, E08, E09, E10, E11, E12



### F-01 — Directory indexing

**Severity:** High | **Source CVSS:** 7.5 | **CWE:** CWE-548 (proposed)  

**Status:** Source-reported; not directly evidenced  

**Affected component:** Web directories

**Observation:** The previous deliverable lists directory indexing. No screenshot or raw directory listing was provided; it also reports HTTP 403 on the report directory. A direct backup URL is not proof of directory indexing.

**Impact:** If enabled, directory listing could expose files and internal structure, facilitating discovery of sensitive artifacts.

**Rating justification:** High severity inherited from the source; independent evidence is needed before treating it as confirmed.

**Remediation:** Disable automatic directory listings and remove confidential artifacts from public roots.

**Retest:** Confirm directories without index documents return a controlled denial or generic page without file listing.

**Evidence:** Prior deliverable only.



### F-04 — Verbose database error disclosure

**Severity:** Medium | **Source CVSS:** 5.3 | **CWE:** CWE-209  

**Status:** Screenshot supplied  

**Affected component:** Patient portal login

**Observation:** The application displays a mysqli_query() warning and MySQL parser error directly to the user.

**Impact:** Reveals implementation and query-processing details, increasing attacker insight and aiding investigation of other flaws.

**Rating justification:** Direct information disclosure with indirect exploitation impact; no credentials are visible in the error itself.

**Remediation:** Disable production error display; return generic responses, log errors to protected server-side storage and monitor anomalous requests.

**Retest:** Malformed input returns generic errors without database driver names, query fragments or stack traces.

**Evidence:** E01



### F-07 — Error-log metadata disclosure

**Severity:** Medium | **Source CVSS:** 5.3 | **CWE:** CWE-532 (proposed; content dependent)  

**Status:** Source-reported; not directly evidenced  

**Affected component:** Web-accessible log artifacts

**Observation:** The previous deliverable identifies log metadata exposure; no log contents, response capture or screenshot is available.

**Impact:** If logs are exposed, they may reveal sensitive operational details or secrets depending on their contents.

**Rating justification:** Medium inherited rating; impact is conditional on verification of exposed content.

**Remediation:** Keep logs outside web roots; restrict permissions; redact sensitive values and rotate logs.

**Retest:** Confirm log endpoints and archived logs are inaccessible over HTTP; inspect controlled samples for sensitive data.

**Evidence:** Prior deliverable only.



### F-06 — Predictable report identifiers

**Severity:** Low | **Source CVSS:** 3.1 | **CWE:** CWE-340 (proposed)  

**Status:** Source-reported; mapping not demonstrated  

**Affected component:** Report references / downloads

**Observation:** The source lists predictable identifiers. Screenshots show sequential local file labels, but local filenames alone do not prove predictable server-side object references.

**Impact:** Predictable references could simplify enumeration if combined with weak authorization. They are not a standalone substitute for access-control testing.

**Rating justification:** Low independent risk pending verification; impact is primarily conditional on F-05.

**Remediation:** Use opaque references where practical and enforce ownership regardless of identifier format.

**Retest:** Confirm identifier changes do not bypass ownership and that external references reveal no unnecessary information.

**Evidence:** E03



## 6. Remediation roadmap

| Priority | Action | Suggested owner |
|---|---|---|
| P0 | 24–48 hours | Remove exposed backups; fix login queries; invalidate affected sessions as appropriate; review historical access and potential clinical/HR exposure; preserve logs. | Application engineering, infrastructure, security/privacy |
| P1 | Within 7 days | Enforce report ownership; disable directory listing if present; suppress verbose errors; restrict logs; validate and close F-05, F-01 and F-07. | Application engineering, infrastructure |
| P2 | Within 30 days | Strengthen PDF protection and issuance; add artifact scanning and authorization regression tests; retest all findings and track closure. | Security, QA, engineering |



**Retest status:** Pending. Closure requires authorized regression testing and documented evidence.

## 7. Evidence appendix

Screenshots are reproduced exactly as supplied, without additional redaction or cropping. They contain confidential information and must be handled accordingly. Use the accompanying evidence directory; original source names are listed for traceability.

### E01 — Patient login exposes a PHP/MySQL syntax warning.

Original: `Screenshot 2026-11-27 223505.png`

![E01: Patient login exposes a PHP/MySQL syntax warning.](mediroza_evidence/E01.png)



### E02 — Login form at time of malformed-input test.

Original: `Screenshot 2026-11-26 123726.png`

![E02: Login form at time of malformed-input test.](mediroza_evidence/E02.png)



### E03 — Patient portal displays three downloadable encrypted PDF reports.

Original: `Screenshot 2026-11-26 123650.png`

![E03: Patient portal displays three downloadable encrypted PDF reports.](mediroza_evidence/E03.png)



### E04 — PDF reader requires a password before opening the document.

Original: `Screenshot 2026-11-26 123631.png`

![E04: PDF reader requires a password before opening the document.](mediroza_evidence/E04.png)



### E05 — PDF analysis identifies legacy encryption.

Original: `Screenshot 2026-11-26 123604.png`

![E05: PDF analysis identifies legacy encryption.](mediroza_evidence/E05.png)



### E06 — Password recovery interface reports a successful match.

Original: `Screenshot 2026-11-26 123550.png`

![E06: Password recovery interface reports a successful match.](mediroza_evidence/E06.png)



### E07 — Report 01 opened in a local PDF reader.

Original: `Screenshot 2026-11-26 123827.png`

![E07: Report 01 opened in a local PDF reader.](mediroza_evidence/E07.png)



### E08 — Report 02 opened in a local PDF reader.

Original: `Screenshot 2026-11-26 124135.png`

![E08: Report 02 opened in a local PDF reader.](mediroza_evidence/E08.png)



### E09 — Report 03 rendered.

Original: `Screenshot 2026-11-27 133659.png`

![E09: Report 03 rendered.](mediroza_evidence/E09.png)



### E10 — Johnny interface shows an attempted import; no successful recovery is established.

Original: `Screenshot 2026-11-26 130500.png`

![E10: Johnny interface shows an attempted import; no successful recovery is established.](mediroza_evidence/E10.png)



### E11 — Kali Hashcat attempt stopped with insufficient allocatable memory.

Original: `Screenshot 2026-11-27 110723.png`

![E11: Kali Hashcat attempt stopped with insufficient allocatable memory.](mediroza_evidence/E11.png)



### E12 — Hashcat status shows Cracked on a subsequent run.

Original: `Screenshot 2026-11-27 at 17.52.13.png`

![E12: Hashcat status shows Cracked on a subsequent run.](mediroza_evidence/E12.png)



### E13 — Browser displays SQL backup header and staff table schema and visible staff data rows.

Original: `Screenshot 2026-11-27 213747.png`

![E13: Browser displays SQL backup header and staff table schema and visible staff data rows.](mediroza_evidence/E13.png)



### E14 — Browser displays shareholder schema and visible ownership records.

Original: `Screenshot 2026-11-27 213837.png`

![E14: Browser displays shareholder schema and visible ownership records.](mediroza_evidence/E14.png)



### E15 — Local read-only viewer derived from SQL: 30 employees, total payroll and maximum salary; individual records displayed.

Original: `mediroza_staff_salaries.png`

![E15: Local read-only viewer derived from SQL: 30 employees, total payroll and maximum salary; individual records displayed.](mediroza_evidence/E15.png)



### E16 — Local read-only viewer derived from SQL: 10 shareholders, 1,000,000 shares and 100% ownership; individual records displayed.

Original: `mediroza_shareholders.png`

![E16: Local read-only viewer derived from SQL: 10 shareholders, 1,000,000 shares and 100% ownership; individual records displayed.](mediroza_evidence/E16.png)



## 8. Sources and handling

- Networkwalks, WK4 Mediroza v1.pdf, pp. 1–7 (linked task brief, retrieved from Google Drive).

- Mediroza_WK4_Busola_Etim-2.pptx, slides 1–11 (prior deliverable; source attribution retained).

- mediroza_db_backup_2019.sql (supplied earlier in the conversation, offline parsed).

- 16 supplied screenshot files, indexed as E01–E16. The supplied PNG files are included without further modification.



Distribution restricted to authorized instructor/client personnel. No live retesting or submission was performed.

