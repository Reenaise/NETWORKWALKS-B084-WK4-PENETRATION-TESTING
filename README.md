<h1 align="center">🛡️ PENETRATION TESTING REPORT</h1>

<h2 align="center">Mediroza General Hospital</h2>

<p align="center"><em>Target: medirozahospital.com</em></p>

<p align="center"><strong>Networkwalks Cybersecurity Internship — Batch B083 — Week 4</strong></p>

<p align="center">
  <img src="https://img.shields.io/badge/Engagement-Black--box-blue" alt="Black-box">
  <img src="https://img.shields.io/badge/Batch-B083-informational" alt="Batch B083">
  <img src="https://img.shields.io/badge/Overall%20Risk-Critical-red" alt="Overall risk: Critical">
</p>

| | |
| - | - |
| **Prepared By** | **Sifa Obedi Kamendu** |
| **Engagement Type** | Black-box Penetration Test (external, unauthenticated) |
| **Authorisation** | Written authorisation granted by the client via Networkwalks |
| **Report Date** | 29 November 2026 |

## 1. Executive Summary

This report presents the findings of a black-box penetration test conducted against the public-facing web application of Mediroza General Hospital (medirozahospital.com). The engagement was carried out under written authorisation from the client as part of the Networkwalks Cybersecurity Internship, Batch B083, Week 4. The objective was to identify exploitable vulnerabilities in the hospital's web infrastructure, demonstrate their real-world impact, and document the results for the client.

During the assessment, three significant vulnerabilities were identified and successfully exploited. First, a SQL injection flaw in the Patient Portal login form allowed authentication to be bypassed entirely, granting unauthorised access to confidential patient pathology reports. Second, the three retrieved PDF lab reports were protected with weak, easily guessable passwords, allowing their contents to be fully recovered. Third, directory listing was found enabled on a legacy directory on the production server, exposing an unauthenticated database backup containing staff personal information, national identification numbers, salary records, and the hospital's shareholder register.

Collectively, these findings represent a critical risk to Mediroza General Hospital. The exposure spans protected patient health information, staff personally identifiable information, and confidential corporate ownership data, all retrievable by any unauthenticated internet user. Immediate remediation is recommended, prioritising the SQL injection vulnerability and removal of the exposed backup file.

## 2. Scope and Methodology

| | |
| - | - |
| **Target** | [**https://medirozahospital.com**](https://medirozahospital.com "https://medirozahospital.com") |
| **Engagement Type** | Full black-box penetration test |
| **Duration** | 5 days |
| **Rules of Engagement** | Testing limited to the in-scope domain only. No social engineering. No denial-of-service testing. |

The assessment followed a standard black-box methodology:

- **Reconnaissance** — WHOIS lookup, DNS resolution (nslookup/dig), HTTP and HTTPS header analysis, and TLS certificate inspection to profile the target's hosting and infrastructure.

- **Enumeration** — Directory and file brute-forcing (ffuf) against the site root and the /patient/ and /staff/ paths to uncover hidden or forgotten resources.

- **Vulnerability analysis** — Manual testing of authentication forms for input-handling weaknesses.

- **Exploitation** — Confirmed weaknesses were exploited to demonstrate real impact (data access), not merely flagged theoretically.

- **Post-exploitation analysis** — Retrieved files were further examined for encryption weaknesses and additional data exposure.

- **Reporting** — All findings were documented with evidence and risk ratings.

**Tools used:** whois, nslookup, dig, curl, openssl s_client, Firefox Developer Tools (Network tab), ffuf, John the Ripper (Johnny GUI), an online PDF hash-extraction utility, and a standard web browser.

**Limitations:** testing was restricted to the externally facing web application. No internal network access, physical access, or social engineering was attempted, in line with the agreed rules of engagement.

## 3. Findings and Proof of Exploitation

### 3.1 SQL Injection Authentication Bypass — Patient Portal (M1)

**Location:** [https://medirozahospital.com/patient/login.php](https://medirozahospital.com/patient/login.php "https://medirozahospital.com/patient/login.php")

**Description:** The patient login form passes user-supplied input directly into a backend SQL query without sanitisation or parameterisation. Submitting the username field as admin'-- with any password value caused the trailing SQL comment operator to remove the password check entirely, authenticating the request without a valid credential.

**Evidence:** the browser Network tab (Figure 1) shows the raw POST request to login.php with username "admin'--" and password "123", followed by a successful redirect into the authenticated "My Reports" area. From this session, three confidential PDF pathology reports were listed and downloaded. Patient names have been redacted in the figures of this report to protect patient confidentiality.

<p align="center">
  <img src="adminloggedin_masked.png" alt="Figure 1" width="85%">
  <br>
  <em>Figure 1 — SQL injection payload in the login request, followed by a successful authenticated redirect into the patient reports area.</em>
</p>

**Impact:** complete bypass of patient authentication, resulting in unauthorised disclosure of protected health information (PHI) belonging to named patients, including lab results, referring clinicians, and report dates.

### 3.2 Weak PDF Encryption on Retrieved Lab Reports (M2)

**Location:** the three PDF files retrieved in Finding 3.1.

**Description:** each retrieved PDF was password-protected (RC4/AES-128, revision 3, identified from the extracted pdf password hash format). The hashes were extracted and attacked using John the Ripper (Johnny GUI) with dictionary and online cracking resources.

**Results:** all three passwords were recovered within seconds, confirming the passwords were weak and predictable rather than randomly generated per patient.

- **Report 1 (Lab Ref LR-2024-1187):** password recovered.

- **Report 2 (Lab Ref LR-2024-1192):** password recovered — a common dictionary word.

- **Report 3 (Lab Ref LR-2024-1205):** password recovered — a common numeric sequence.

<p align="center">
  <img src="report1opened_masked.png" alt="Figure 2" width="85%">
  <br>
  <em>Figure 2 — A retrieved pathology report opened after its PDF password was recovered (patient identifiers redacted).</em>
</p>

<p align="center">
  <img src="report3crackd.png" alt="Figure 3" width="85%">
  <br>
  <em>Figure 3 — Johnny (John the Ripper) reporting a successful crack against one of the extracted PDF password hashes.</em>
</p>

**Impact:** all three confidential lab reports were fully readable, confirming that the PDF password protection provided no meaningful barrier to disclosure once the files were obtained.

### 3.3 Exposed Legacy Directory and Database Backup Disclosure (M3)

**Location:** [https://medirozahospital.com/old/](https://medirozahospital.com/old/ "https://medirozahospital.com/old/")

**Description:** directory brute-forcing identified a legacy "/old/" directory left accessible on the production server with directory listing (autoindex) enabled. The directory contained a single file, mediroza_db_backup_2019.sql, downloadable without any authentication.

<p align="center">
  <img src="olddirectory.png" alt="Figure 4" width="85%">
  <br>
  <em>Figure 4 — Directory listing on the production server exposing an unauthenticated database backup file.</em>
</p>

**Contents of the exposed backup:**

- A staff table of 30 hospital employees, including full name, job title, department, email address, phone number, national identification number, monthly salary, and date joined.

- A shareholders table listing 10 individuals and entities, their shareholding percentage, number of shares held, and share class, revealing the hospital's private ownership structure.

**Impact:** this is the most severe finding of the engagement. It discloses sensitive personal information, including national ID numbers that enable identity theft, confidential salary data, and non-public corporate ownership information for the entire organisation, without any authentication whatsoever.

## 4. Risk Rating

| | | |
| - | - | - |
| **Finding** | **Risk Rating** | **Justification** |
| SQL injection authentication bypass (Patient Portal) | 🔴 **Critical** | Trivial to exploit, requires no prior authentication, and directly discloses patient PHI. Classic OWASP Top 10 Injection vulnerability. |
| Weak PDF passwords on lab reports | 🟠 **High** | Requires prior access to the files (chained to Finding 3.1) but defeats the only control protecting report content once downloaded. |
| Exposed /old/ directory and database backup | 🔴 **Critical** | Unauthenticated, trivially discoverable, and discloses PII, national ID numbers, salary and shareholder data for the entire organisation. |

**Overall engagement risk:** Critical. Multiple unauthenticated paths exist to highly sensitive patient, staff and corporate data.

## 5. Recommendations and Remediation

### 5.1 SQL Injection (Critical)

- Rewrite all database queries using parameterised queries / prepared statements.

- Apply strict server-side input validation on all authentication fields.

- Deploy a Web Application Firewall (WAF) as a defence-in-depth measure.

- Add account lockout and rate limiting to login endpoints.

### 5.2 Weak PDF Passwords (High)

- Avoid relying on static, predictable PDF passwords; protect report content behind the authenticated portal session itself. If PDF-level protection is still required, generate long, random, per-report passwords and never reuse them across patients.

### 5.3 Exposed Legacy Directory and Database Backup (Critical)

- Immediately remove the /old/ directory and the database backup file from the public web root.

- Disable directory listing (autoindex) server-wide.

- Store backups outside the web root, encrypted at rest, under a documented retention and secure-disposal policy.

- Treat this as a data breach: rotate any credentials present in the backup and assess notification obligations to affected staff and the relevant data protection authority, given the exposure of national ID numbers and salary data.

### 5.4 General Recommendations

- Conduct regular, scheduled penetration tests and automated vulnerability scanning, and implement centralised logging and alerting for authentication anomalies and mass file downloads.

- Provide secure coding training to the development team responsible for the Mediroza CMS.

## 6. Conclusion

This engagement demonstrates that Mediroza General Hospital's patient portal and web server configuration currently expose highly sensitive patient, staff and corporate data to any unauthenticated internet user. The recommendations above should be actioned immediately, beginning with the Critical-rated findings, to bring the environment to an acceptable level of risk.**PENETRATION TESTING REPORT**  
**Mediroza General Hospital**  
*Target: medirozahospital.com*  
Networkwalks Cybersecurity Internship — Batch B083 — Week 4  
  
|  |  |  
| - | - |  
| **Prepared By** |  **Sifa Obedi Kamendu** |  
| **Engagement Type** |  Black-box Penetration Test (external, unauthenticated) |  
| **Authorisation** |  Written authorisation granted by the client via Networkwalks |  
| **Report Date** |  29 November 2026 |  
  
   
**1. Executive Summary**  
This report presents the findings of a black-box penetration test conducted against the public-facing web application of Mediroza General Hospital (medirozahospital.com). The engagement was carried out under written authorisation from the client as part of the Networkwalks Cybersecurity Internship, Batch B083, Week 4. The objective was to identify exploitable vulnerabilities in the hospital's web infrastructure, demonstrate their real-world impact, and document the results for the client.  
During the assessment, three significant vulnerabilities were identified and successfully exploited. First, a SQL injection flaw in the Patient Portal login form allowed authentication to be bypassed entirely, granting unauthorised access to confidential patient pathology reports. Second, the three retrieved PDF lab reports were protected with weak, easily guessable passwords, allowing their contents to be fully recovered. Third, directory listing was found enabled on a legacy directory on the production server, exposing an unauthenticated database backup containing staff personal information, national identification numbers, salary records, and the hospital's shareholder register.  
Collectively, these findings represent a critical risk to Mediroza General Hospital. The exposure spans protected patient health information, staff personally identifiable information, and confidential corporate ownership data, all retrievable by any unauthenticated internet user. Immediate remediation is recommended, prioritising the SQL injection vulnerability and removal of the exposed backup file.  
**2. Scope and Methodology**  
  
|  |  |  
| - | - |  
| **Target** |  [**https://medirozahospital.com**](https://medirozahospital.com "https://medirozahospital.com") |  
| **Engagement Type** |  Full black-box penetration test |  
| **Duration** |  5 days |  
| **Rules of Engagement** |  Testing limited to the in-scope domain only. No social engineering. No denial-of-service testing. |  
  
   
The assessment followed a standard black-box methodology:  
- Reconnaissance — WHOIS lookup, DNS resolution (nslookup/dig), HTTP and HTTPS header analysis, and TLS certificate inspection to profile the target's hosting and infrastructure.  
- Enumeration — Directory and file brute-forcing (ffuf) against the site root and the /patient/ and /staff/ paths to uncover hidden or forgotten resources.  
- Vulnerability analysis — Manual testing of authentication forms for input-handling weaknesses.  
- Exploitation — Confirmed weaknesses were exploited to demonstrate real impact (data access), not merely flagged theoretically.  
- Post-exploitation analysis — Retrieved files were further examined for encryption weaknesses and additional data exposure.  
- Reporting — All findings were documented with evidence and risk ratings.  
Tools used: whois, nslookup, dig, curl, openssl s_client, Firefox Developer Tools (Network tab), ffuf, John the Ripper (Johnny GUI), an online PDF hash-extraction utility, and a standard web browser.  
Limitations: testing was restricted to the externally facing web application. No internal network access, physical access, or social engineering was attempted, in line with the agreed rules of engagement.  
**3. Findings and Proof of Exploitation**  
**3.1  SQL Injection Authentication Bypass — Patient Portal (M1)**  
Location: [https://medirozahospital.com/patient/login.php](https://medirozahospital.com/patient/login.php "https://medirozahospital.com/patient/login.php")  
Description: The patient login form passes user-supplied input directly into a backend SQL query without sanitisation or parameterisation. Submitting the username field as admin'-- with any password value caused the trailing SQL comment operator to remove the password check entirely, authenticating the request without a valid credential.  
Evidence: the browser Network tab (Figure 1) shows the raw POST request to login.php with username "admin'--" and password "123", followed by a successful redirect into the authenticated "My Reports" area. From this session, three confidential PDF pathology reports were listed and downloaded. Patient names have been redacted in the figures of this report to protect patient confidentiality.  
![Figure 1](adminloggedin_masked.png)  
*Figure 1 — SQL injection payload in the login request, followed by a successful authenticated redirect into the patient reports area.*  
Impact: complete bypass of patient authentication, resulting in unauthorised disclosure of protected health information (PHI) belonging to named patients, including lab results, referring clinicians, and report dates.  
**3.2  Weak PDF Encryption on Retrieved Lab Reports (M2)**  
Location: the three PDF files retrieved in Finding 3.1.  
Description: each retrieved PDF was password-protected (RC4/AES-128, revision 3, identified from the extracted pdf password hash format). The hashes were extracted and attacked using John the Ripper (Johnny GUI) with dictionary and online cracking resources.  
Results: all three passwords were recovered within seconds, confirming the passwords were weak and predictable rather than randomly generated per patient.  
- Report 1 (Lab Ref LR-2024-1187): password recovered.  
- Report 2 (Lab Ref LR-2024-1192): password recovered — a common dictionary word.  
- Report 3 (Lab Ref LR-2024-1205): password recovered — a common numeric sequence.  
![Figure 2](report1opened_masked.png)  
*Figure 2 — A retrieved pathology report opened after its PDF password was recovered (patient identifiers redacted).*  
![Figure 3](report3crackd.png)  
*Figure 3 — Johnny (John the Ripper) reporting a successful crack against one of the extracted PDF password hashes.*  
Impact: all three confidential lab reports were fully readable, confirming that the PDF password protection provided no meaningful barrier to disclosure once the files were obtained.  
**3.3  Exposed Legacy Directory and Database Backup Disclosure (M3)**  
Location: [https://medirozahospital.com/old/](https://medirozahospital.com/old/ "https://medirozahospital.com/old/")  
Description: directory brute-forcing identified a legacy "/old/" directory left accessible on the production server with directory listing (autoindex) enabled. The directory contained a single file, mediroza_db_backup_2019.sql, downloadable without any authentication.  
![Figure 4](olddirectory.png)  
*Figure 4 — Directory listing on the production server exposing an unauthenticated database backup file.*  
Contents of the exposed backup:  
- A staff table of 30 hospital employees, including full name, job title, department, email address, phone number, national identification number, monthly salary, and date joined.  
- A shareholders table listing 10 individuals and entities, their shareholding percentage, number of shares held, and share class, revealing the hospital's private ownership structure.  
Impact: this is the most severe finding of the engagement. It discloses sensitive personal information, including national ID numbers that enable identity theft, confidential salary data, and non-public corporate ownership information for the entire organisation, without any authentication whatsoever.  
**4. Risk Rating**  
  
|  |  |  |  
| - | - | - |  
| **Finding** |  **Risk Rating** |  **Justification** |  
| SQL injection authentication bypass (Patient Portal) |  **Critical** |  Trivial to exploit, requires no prior authentication, and directly discloses patient PHI. Classic OWASP Top 10 Injection vulnerability. |  
| Weak PDF passwords on lab reports |  **High** |  Requires prior access to the files (chained to Finding 3.1) but defeats the only control protecting report content once downloaded. |  
| Exposed /old/ directory and database backup |  **Critical** |  Unauthenticated, trivially discoverable, and discloses PII, national ID numbers, salary and shareholder data for the entire organisation. |  
  
   
Overall engagement risk: Critical. Multiple unauthenticated paths exist to highly sensitive patient, staff and corporate data.  
**5. Recommendations and Remediation**  
**5.1  SQL Injection (Critical)**  
- Rewrite all database queries using parameterised queries / prepared statements.  
- Apply strict server-side input validation on all authentication fields.  
- Deploy a Web Application Firewall (WAF) as a defence-in-depth measure.  
- Add account lockout and rate limiting to login endpoints.  
**5.2  Weak PDF Passwords (High)**  
- Avoid relying on static, predictable PDF passwords; protect report content behind the authenticated portal session itself. If PDF-level protection is still required, generate long, random, per-report passwords and never reuse them across patients.  
**5.3  Exposed Legacy Directory and Database Backup (Critical)**  
- Immediately remove the /old/ directory and the database backup file from the public web root.  
- Disable directory listing (autoindex) server-wide.  
- Store backups outside the web root, encrypted at rest, under a documented retention and secure-disposal policy.  
- Treat this as a data breach: rotate any credentials present in the backup and assess notification obligations to affected staff and the relevant data protection authority, given the exposure of national ID numbers and salary data.  
**5.4  General Recommendations**  
- Conduct regular, scheduled penetration tests and automated vulnerability scanning, and implement centralised logging and alerting for authentication anomalies and mass file downloads.  
- Provide secure coding training to the development team responsible for the Mediroza CMS.  
**6. Conclusion**  
This engagement demonstrates that Mediroza General Hospital's patient portal and web server configuration currently expose highly sensitive patient, staff and corporate data to any unauthenticated internet user. The recommendations above should be actioned immediately, beginning with the Critical-rated findings, to bring the environment to an acceptable level of risk.  
