<div align="center">
  
## Mediroza Hospital — Web Application Penetration Test
*Authorized black-box penetration test carried out as part of my Network Walks Cybersecurity Internship*

</div>

---

## Project Overview

This project involved an authorized 5-day black-box penetration test against the Mediroza Hospital web application.

The assessment followed a structured penetration-testing methodology, beginning with reconnaissance and service enumeration and progressing through authentication testing, SQL injection, document analysis, metadata investigation, and database exposure.

Rather than treating each vulnerability as an isolated issue, the engagement demonstrated how individual weaknesses could be chained together to progressively access more sensitive information.

## Attack Chain

```
Initial Reconnaissance
      ↓
Web Service Enumeration
      ↓
Authentication Mechanism Testing
      ↓
Username Enumeration
      ↓
SQL Injection Exploitation
      ↓
Authentication Bypass
      ↓
Access to Patient Reports
      ↓
Password Cracking
      ↓
PDF Metadata Inspection
      ↓
Discovery of Exposed /old/ Directory
      ↓
Database Backup Extraction
      ↓
Exposure of Sensitive Staff & Shareholder Data
```

## 🎯 Objectives

The main goals of this project were to:

- Conduct reconnaissance on the target system
- Discover exposed services and application entry points
- Evaluate how the authentication mechanisms work
- Detect username enumeration weaknesses
- Test how user input is handled for SQL injection flaws
- Determine the impact of bypassing authentication
- Obtain and review the patient reports authorized for access
- Evaluate the strength of the password-protected PDFs
- Examine document metadata for additional leaked details
- Locate exposed backup files and directories
- Review the discovered database backup
- Document all vulnerabilities along with evidence, risks, and remediation advice

## 🛠️ Tools Used

| Tool         | Purpose                                      |
|--------------|-----------------------------------------------|
| Kali Linux | Main operating system used for all reconnaissance and testing work |
| Gobuster     | Directory and file enumeration                |
| sqlmap       | Automated SQL injection testing               |
| pdfcrack     | Password cracking                             |
| QPDF         | PDF decryption                                |
| ExifTool     | Metadata analysis                             |
| wget         | File retrieval                                |
| grep / sed   | Database backup analysis                      |

## Assessment Phases

### 1. Reconnaissance

DNS lookups and service identification were carried out to understand the target's publicly reachable infrastructure.

```
nslookup medirozahospital.com
```

This resolved to:

```
199.188.201.16
```

Further HTTP-level recon was done using curl along with manual browsing.

### 2. Web Enumeration

Reviewing the application's source code surfaced the following login endpoints:

```
/staff/login.php
/patient/login.php
```

Gobuster was used to brute-force directories and files.

**⚠️ Enumeration Challenge**

Gobuster's first pass returned a number of apparent 200 OK hits.

Rather than taking these at face value, a clearly nonexistent URL was tested — which revealed the app was serving a browser-verification page no matter what path was requested.

Key takeaway:

> A 200 OK response code by itself doesn't prove a resource is real.

Findings were cross-checked using response size, page content, response headers, and known-bad paths.

### 3. Authentication Testing

The patient login form behaved differently depending on whether the submitted username existed, for instance:

```
Username not found
```

This confirmed a username enumeration issue, letting an attacker figure out which accounts were valid.

### 4. SQL Injection

Entering a single quote into the patient login form caused a database error, showing that user input was being passed into a SQL query without proper sanitization.

The first few injection attempts weren't successful. After studying the app's responses more closely, the following payload bypassed login:

```
admin' --
```

This gave access to the restricted patient section.

**Key Lesson**

Spotting a SQL injection flaw doesn't guarantee exploitation on the first try — careful, methodical testing based on the app's behavior was what got the bypass working.

### 📄 5. Patient Report Analysis

Once logged in, the patient portal showed three password-protected PDF files:

```
patient_report_1.pdf
patient_report_2.pdf
patient_report_3.pdf
```

pdfcrack, paired with the rockyou.txt wordlist, was used to crack the passwords of all three PDFs:

```
$ pdfcrack --wordlist=/usr/share/wordlists/rockyou.txt patient_report_1.pdf
found user-password: '123456'

$ pdfcrack --wordlist=/usr/share/wordlists/rockyou.txt patient_report_2.pdf
found user-password: 'password'

$ pdfcrack --wordlist=/usr/share/wordlists/rockyou.txt patient_report_3.pdf
found user-password: '!@#$%^&'

```

### 🔧 6. QPDF Troubleshooting

Decrypting one of the cracked PDFs required QPDF.

The first install attempt failed with:

```
Unable to locate package qpdf
```

After refreshing the package lists and digging into why, the install succeeded by forcing an IPv4 connection:

```
sudo apt -o Acquire::ForceIPv4=true install qpdf
```

This was confirmed with:

```
qpdf --version
```

**Another Troubleshooting Moment**

An attempt to decrypt the file returned:

```
No such file or directory
```

The problem wasn't QPDF — the file was actually sitting in `~/Downloads`, while the terminal was pointed at `/home/kali`.

It was tracked down using:

```
find ~ -name "patient_report_3.pdf"
```

A solid reminder to double-check file locations and working directory before assuming a tool is broken.

### 🕵🏽 7. Metadata Analysis

Once report 3 was decrypted, its metadata was pulled using ExifTool:

```
exiftool patient_report_3.pdf
```

This returned:

```
Author   : j.malik
Comments : DB backup moved to /old before site migration, do not delete
```

This detail pointed toward where to look next.

### 🗄️ 8. Exposed Database Backup

Acting on that clue, the following location was checked:

```
/old/
```

Directory listing was enabled, exposing:

```
mediroza_db_backup_2019.sql
```

This backup file was pulled down for review. Table structures were identified with:

```
grep -E "CREATE TABLE|INSERT INTO" mediroza_db_backup_2019.sql
```

Among the tables found were:

```
staff
shareholders
```

Searching for the metadata author's name:

```
grep -i "malik" mediroza_db_backup_2019.sql
```

...linked the PDF metadata directly to a staff record.

The backup also held shareholder details, including:

- Shareholder names
- Ownership percentages
- Shares held
- Share classes


## 🧠 Key Lessons Learned

**1. Verify automated results**
Automated tools can mislead — manual checking is non-negotiable.

**2. Even failed attempts teach you something**
Payloads and cracking attempts that didn't pan out still pointed to what to try next.

**3. Follow the trail**

The key findings built directly on one another:

```
SQL Injection
     ↓
Patient Reports
     ↓
PDF Metadata
     ↓
/old/
     ↓
Database Backup
```

**4. Small leaks can lead somewhere big**
A seemingly minor metadata field in a PDF ended up being the clue that exposed a full database backup.

**5. Troubleshooting is part of the job**

This project meant working through:

- Misleading enumeration results
- SQL injection payload tuning
- Package install issues
- File path confusion

These moments drove home that real pentesting is about solving problems, not just running commands from memory.

## 🛡️ Fixes & Recommendations

- Show generic error messages on login so usernames can't be guessed.
- Use parameterized queries to stop SQL injection.
- Strengthen login and access controls.
- Limit who can access patient records.
- Use strong passwords on all encrypted files.
- Clean metadata out of documents before sharing them.
- Never store database backups in public folders.
- Keep backups outside the web root.
- Turn off directory listing where it's not needed.
- Restrict access to staff and shareholder data.

## 📸 Evidence

### Reconnaissance
![Nslookup Result](screenshots/nslookup1.png)

### Username Enumeration
![Username Not Found](screenshots/m1-username.not.found.png)

### Password Cracking
![Password Recovery](screenshots/m2_1_password%20recovery.png)
![Password Report 2](screenshots/m2_2_password_report.png)
![Password Report 3](screenshots/m2_3_password_report.png)

### PDF Access
![PDF 1 Opened](screenshots/pdf1.opened.png)
![PDF 2 Password](screenshots/pdf2-pswd.png)
![PDF 2 Opened](screenshots/pdf2.opened.png)

### Metadata Analysis
![Metadata Clue](screenshots/m3_1_metadata_clue.png)

### Database Backup
![Backup Download](screenshots/m3_2_backup_download.png)

### Staff & Shareholder Data
![Staff Data A](screenshots/m3_staff_data_a.png)
![Staff Data B](screenshots/m3_staff_data_b.png)
![Shareholder Data](screenshots/m3_4_shareholder_data.png)

## ⚠️ Disclaimer

This project was completed for educational and cybersecurity training purposes, and all activity stayed within an authorized scope.

## 👧 Author
**Owoseni Fiyinfoluwa Faithfulness**

Cybersecurity Intern at Network Walks

## 📌 Project Information 

**Project:** Mediroza Hospital — Web Application Penetration Test|
**Week:** 04|
**Program Name:** Cybersecurity at Networkwalks|
**Repository:** Github
