# Penetration Testing Report
**Black-Box Security Assessment & Vulnerability Review — Mediroza General Hospital**  
*NetworkWalks Cybersecurity Training — Week 4*

---

## Project Overview

This repository contains a sanitised, portfolio-ready **Black-Box Penetration Testing & Vulnerability Assessment Report** conducted over a **5-day** period for **Mediroza General Hospital** as part of the NetworkWalks Cybersecurity Training programme (Week 4).

The assessment evaluates web application security, authentication handling, document encryption strength, and backup storage practices using Kali Linux, WHOIS, nslookup, cURL, WhatWeb, WAFW00F, and John the Ripper. In accordance with responsible disclosure and data privacy standards, all sensitive patient records, staff/shareholder details, credentials, and raw exploit payloads have been omitted.

---

## Assessment Metadata

| Attribute | Details |
| :--- | :--- |
| **Assessment Type** | Black-box penetration test and vulnerability assessment |
| **Programme** | NetworkWalks Cybersecurity Training |
| **Assessment Period** | 5 Days |
| **Author** | Mukta Ramdasi |
| **Publication Status** | Sanitised portfolio copy; sensitive evidence withheld |

> **Confidentiality Notice:** This public-facing report omits patient records, employee/shareholder details, recovered passwords, session data, raw database contents, and reusable exploit requests. The supplied training brief describes an authorised exercise limited to the assigned target.

---

## 1. Executive Summary

This report documents a Week 4 black-box security assessment completed over a **5-day period** as part of a NetworkWalks cybersecurity training exercise. The practical work covered reconnaissance, web application inspection, a reported authentication weakness, password auditing of three PDF reports, and review of an exposed database backup.

The author reports completing the practical milestones: initial access, retrieval of three password-protected PDF laboratory reports, recovery of access to all three files, and discovery/review of staff- and shareholder-related database information. The formal report was prepared after those practical activities.

> **Evidence Qualification:** The supplied login screenshot demonstrates a verbose SQL syntax error. It does not independently show the complete successful authentication-bypass sequence. Therefore, the bypass is recorded as author-reported, while SQL error disclosure is directly visible in the supplied screenshot.

---

## 2. Scope and Authorisation

The supplied NetworkWalks brief states that written authorisation was granted for testing the assigned target domain only. The exercise was limited to the agreed scope and prohibited social engineering, denial-of-service testing, and testing outside the authorised target. This report treats the work as an educational training exercise.

---

## 3. Tools and Techniques

| Tool / Technique | Purpose |
| :--- | :--- |
| **Kali Linux** | Assessment environment |
| **WHOIS** | Domain registration and name-server reconnaissance |
| **nslookup** | DNS resolution |
| **cURL** | HTTP response/header inspection |
| **WhatWeb** | Web technology fingerprinting |
| **WAFW00F** | Web application firewall identification |
| **Browser inspection** | Review of web pages, portal behaviour and directory indexes |
| **John the Ripper (JtR)** | PDF password-auditing workflow, as reported by the author |
| **`JTR_default_password.txt`; `fasttrack.txt`** | Wordlists reported as used for PDF password auditing |

---

## 4. Methodology and Activities

### 4.1 Reconnaissance
WHOIS, nslookup, cURL, WhatWeb and WAFW00F were used for domain/DNS reconnaissance, HTTP inspection, technology fingerprinting and firewall identification. Screenshots supplied by the author document these activities. Specific infrastructure values are omitted.

### 4.2 Web Enumeration
The author inspected the sitemap and `robots.txt` and reviewed exposed patient/staff directory indexes. The evidence indicates directory listing was enabled in application-related locations. Exact paths and file listings are omitted from this public report.

### 4.3 Patient Portal and Initial Access
The author reports that an SQL-injection-related weakness enabled access to the patient portal. A supplied screenshot shows a verbose MySQL syntax error after a crafted username submission. This supports SQL error disclosure, but the screenshot alone does not prove the complete authentication bypass.

### 4.4 PDF Password Auditing
The author reports retrieving three password-protected laboratory PDF reports and recovering access to all three using John the Ripper with `JTR_default_password.txt` and `fasttrack.txt`. Three password-recovery result screenshots were supplied. Passwords, patient identifiers and document contents are excluded.

### 4.5 Database Backup Review
The author reports finding and reviewing an exposed SQL database backup containing staff- and shareholder-related tables. Supplied screenshots include database output. Names, salary figures, personal identifiers, shareholder details, raw SQL and exact backup locations are not reproduced.

---

## 5. Findings and Risk Assessment

| ID / Finding | Severity | Evidence Qualification |
| :--- | :--- | :--- |
| **F-01** — SQL-injection-related authentication weakness | **Critical (provisional)** | Successful access reported by author; login screenshot directly shows verbose SQL error disclosure, not the complete bypass. |
| **F-02** — Weak password protection on three PDF reports | **High** | Author reports recovery for all three files; three result screenshots supplied. Passwords and contents withheld. |
| **F-03** — Exposed database backup | **Critical (provisional)** | Author reports access and review; screenshots show database output. Sensitive records withheld. |
| **F-04** — Directory indexing | **Medium** | Directory-listing screenshots supplied; exact paths omitted. |
| **F-05** — Path disclosure through `robots.txt` | **Informational / Low** | Path names may be disclosed, but `robots.txt` is not an access-control mechanism. |
| **F-06** — Technology information disclosure | **Informational** | Reconnaissance identified technology information; disclosure alone does not prove exploitability. |

*Severity ratings are qualitative training-assessment ratings. Provisional ratings should be validated against complete evidence and the system owner's context.*

---

## 6. Recommendations

1. Use parameterised queries/prepared statements for database operations.
2. Return generic errors to users and retain detailed diagnostics in protected logs.
3. Enforce server-side authorisation for every patient-document request.
4. Do not rely on PDF passwords as the primary access-control mechanism; use strong unique credentials if required.
5. Store backups outside the public web root, encrypt them and restrict access.
6. Disable directory indexing unless required.
7. Do not use `robots.txt` to protect confidential resources; implement authentication and authorisation.
8. Review logs and retest remediation within the authorised scope.

---

## 7. Evidence Register

The evidence register describes the screenshots and artifacts supplied for this assessment. The screenshots are not embedded in this repository. This is a sanitised report draft; originals remain private and redacted copies may be added later after review.

| Evidence Group | What It Supports | Handling |
| :--- | :--- | :--- |
| **Reconnaissance** | WHOIS, DNS, HTTP, technology and WAF-identification activity | Sanitise infrastructure details before publication. |
| **Web enumeration** | Sitemap, `robots.txt` and directory-index observations | Remove sensitive paths/listings. |
| **Portal screenshots** | Portal page, report listing and SQL error disclosure | Redact patient data and identifiers. |
| **Password audit** | Three password-recovery results | Never publish passwords, hashes or report contents. |
| **Database screenshots** | Database backup and staff/shareholder table review | Keep private; redact records, salary data and identifiers. |

---

## 8. Limitations and Data Handling

This portfolio copy is intentionally sanitised. The supplied screenshots include information that should not be placed in a public repository. The report does not reproduce patient records, employee/shareholder details, passwords, session tokens, raw SQL or exact sensitive resource locations. Some outcomes are based on the author's account because the supplied screenshots do not independently prove every step.

---

## 9. Conclusion

The practical assessment covered reconnaissance, web enumeration, a reported patient-portal authentication weakness, password auditing of three PDF reports, and review of an exposed database backup. The work highlighted the importance of secure query handling, robust access controls, safe document handling and private backup storage. It also reinforced the need to distinguish observed facts from reported outcomes and redact sensitive information before public disclosure.

---

## Disclaimer

This report is for educational and portfolio documentation only. The supplied training brief states that the exercise was authorised and limited to the assigned target. Do not apply these techniques to any system without explicit written permission. No real patient, employee or shareholder information is intentionally published here.
---
## Author & Connect

* **Author:** Mukta Ramdasi
* **LinkedIn:** [Mukta Ramdasi](www.linkedin.com/in/mukta-ramdasi-605350335)
