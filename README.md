# 🛡️ Networkwalks — Week 4: Healthcare Web Application Security Assessment

![Week](https://img.shields.io/badge/Week-04-8A2BE2?style=flat-square) ![Cohort](https://img.shields.io/badge/Cohort-B084-007ACC?style=flat-square) ![Platform](https://img.shields.io/badge/OS-Kali%20Linux-557C94?style=flat-square&logo=kalilinux&logoColor=white) ![Focus](https://img.shields.io/badge/Focus-Web%20Security-B22222?style=flat-square)

> A **sanitized portfolio summary** of a supervised, authorized black-box assessment conducted during the Networkwalks cybersecurity internship. The full technical report and sensitive evidence are retained privately for instructor review.

## 📌 Overview

For Week 4, I assessed a healthcare web-application training target as part of the **Networkwalks Cybersecurity Internship, Cohort B084**. The exercise followed a four-milestone workflow: authentication assessment, encrypted-document security, metadata and exposure analysis, and professional reporting.

The work was carried out on **Kali Linux**, with findings documented and evidence integrity verified using SHA-256.

## 🎯 Objectives and outcomes

| Milestone | Objective | Outcome |
| --- | --- | --- |
| M1 — Initial access | Evaluate authentication handling and assess portal access | Documented inconsistent login responses, database error disclosure, and an observed authenticated reports page; the original successful login transaction was not preserved |
| M2 — Document protection | Assess three encrypted training PDFs | Extracted PDF password hashes, recovered **3/3 passwords** using John the Ripper, and verified decrypted copies with `qpdf` |
| M3 — Sensitive information exposure | Correlate document metadata with server exposure | Identified a metadata clue and verified an exposed legacy backup containing confidential staff and ownership information |
| M4 — Reporting | Produce a professional technical assessment | Prepared a seven-page confidential report with risk ratings, evidence register, remediation guidance, and integrity-checked supporting files |

## 🧰 Environment and tools

| Category | Tools |
| --- | --- |
| Operating system | Kali Linux |
| Web and HTTP review | Firefox, `curl`, OpenSSL |
| Offline password audit | `pdf2john`, John the Ripper |
| PDF analysis | `qpdf`, ExifTool |
| Evidence and reporting | Linux CLI, SHA-256, Pandoc, Chromium |

## 🔎 Key security lessons

- **Authentication:** Distinct login errors can reveal account existence, while unsafely handled input may expose backend errors.
- **Document security:** Weak, reused, or guessable passwords undermine encrypted document protection; access control must not depend on passwords alone.
- **Metadata hygiene:** Internal notes and author fields can reveal information about infrastructure and operational practices.
- **Backup management:** Legacy files should not be accessible through public web storage.
- **Reporting discipline:** Record observed results, separate claims from available evidence, redact private information, and retain integrity checks.

## 🛠️ Recommended improvements

1. Use prepared statements and generic authentication error messages.
2. Protect reports behind robust authorization checks; use strong document passwords where applicable.
3. Remove sensitive metadata from externally distributed documents.
4. Move backups outside public web directories and restrict access.
5. Disable unnecessary directory indexing and review security headers and session settings.
6. Retest after remediation and maintain a confidential evidence trail.

## 🔐 Evidence handling

**The public repository intentionally does not include:**

- Patient reports or decrypted copies
- PDF hashes, passwords, or session details
- Login payloads or exploit instructions
- Employee identities, salary records, shareholder records, or database dumps
- The confidential penetration testing report or unrestricted target screenshots

All supporting materials remain in the designated **private submission package**. This public README is intended to demonstrate methodology and learning outcomes without redistributing sensitive information.

## 📁 Repository structure

```text
.
├── README.md
└── .gitignore
```

## 👤 Author

**Ibrahim Daramola** · Networkwalks Cybersecurity Internship · Cohort B084  
[GitHub](https://github.com/Zaid-ul) · [LinkedIn](https://www.linkedin.com/in/ibrahim-daramola-4597a5292/)

---

*Authorized supervised security assessment. This is a sanitized portfolio entry, not a disclosure of confidential assessment artifacts.*
