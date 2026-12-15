# Email Threat Intelligence Investigation

> Analysis performed using [PhishCheck](https://github.com/kaelthlab0/PhishCheck), a Python-based email analysis tool I developed.

## Project Overview
A practical email threat intelligence investigation of a suspicious internship-related email. The objective was to examine email authentication, investigate the sending IP address, analyse domain reputation, extract indicators of compromise (IOCs), and identify potential phishing indicators.

> **Note:** The email analysed was created for this case study as an example. All sender details, company names, personal data and unique identifiers have been redacted or replaced with placeholders.

## Tools Used
- **[PhishCheck](https://github.com/kaelthlab0/PhishCheck)** – Python-based email analysis tool developed by me
- **VirusTotal** – IP and domain reputation analysis
- **AbuseIPDB** – IP abuse reputation analysis
- **Gmail** – Email header and authentication analysis
- **LinkedIn** – Company identity investigation

## Investigation Activities

### 1. Email Header Analysis
- Examined From, Return-Path, Reply-To and Received headers
- Identified the sending IP address
- Analysed SPF, DKIM and DMARC results

### 2. IP Reputation Analysis
- Investigated the sending IP using VirusTotal
- Checked abuse confidence score and reported categories using AbuseIPDB
- Compared findings from both sources

### 3. Domain Investigation
- Analysed the sender domain and related subdomain
- Checked domain reputation and registration information

### 4. Phishing Indicator Analysis
- Extracted URLs and attachment metadata using PhishCheck
- Examined company identity inconsistencies
- Identified an internship-related payment request

## Key Findings
- SPF, DKIM and DMARC authentication passed
- VirusTotal showed no vendor detections in the checked results
- AbuseIPDB contained one email-spam report
- Company identity inconsistencies were observed
- An internship-related payment request was identified
- Further verification was required

## Final Assessment
The email was classified as **suspicious** and potentially associated with an internship fee scam. The available evidence was insufficient to conclusively establish fraud. No payment was made.

PhishCheck scored the email low (6/100) because authentication passed and no technical red flags were found. The email was still treated as suspicious because of the internship payment request and the company identity inconsistencies. Passing SPF, DKIM and DMARC only shows that the sender is authorised by its own domain, not that the sender is trustworthy.

## Evidence

### PhishCheck output

![PhishCheck results (1 of 2)](evidence/phishcheck-results.png)
![PhishCheck results (2 of 2)](evidence/phishcheck-results2.png)

*Redacted reproduction of PhishCheck output. Identifying details have been replaced with placeholders.*

### Attachment and indicators (redacted text)

```
ATTACHMENTS (1)
  ! [REDACTED]_Offer_Letter.pdf  (application/pdf, 159553 bytes)
    sha256 [REDACTED]
    - commonly used as a phishing lure

INDICATORS TO BLOCK / HUNT
  sender domains : [SENDER-DOMAIN]
  domains        : [SENDER-DOMAIN], linkedin.com
  urls           : https://[SUBDOMAIN].[SENDER-DOMAIN]/,
                   https://[SUBDOMAIN].[SENDER-DOMAIN]/membership,
                   https://tracking.[SENDER-DOMAIN]/tracking/unsubscribe?d=[REDACTED],
                   https://www.linkedin.com/company/[REDACTED]/home/
  file hashes    : [REDACTED]
```

### Reputation checks

Screenshots of the VirusTotal and AbuseIPDB results are not included because they display the sender's IP address, domain and hosting details. The results are summarised below instead.

| Source | Result |
|---|---|
| VirusTotal | 0 vendor detections in the checked results (sender IP and domain withheld) |
| AbuseIPDB | 1 email-spam report (IP withheld) |

Full report: [Email-Threat-Intelligence-Report.pdf](reports/Email-Threat-Intelligence-Report.pdf)

## Repository Structure
```
Email-Threat-Intelligence-Case-Study/
├── README.md
├── reports/
│   └── Email-Threat-Intelligence-Report.pdf
└── evidence/
    ├── phishcheck-results.png
    └── phishcheck-results2.png
```

## Skills Demonstrated
Email header analysis · Email authentication · OSINT investigation · IP reputation analysis · Domain investigation · Phishing detection · IOC extraction · Security report writing

## Disclaimer
This is a beginner-level practical investigation. Identifying information, personal data and sensitive email content have been redacted. Screenshots and text blocks are redacted reproductions in which sensitive values were replaced with placeholders. Findings reflect the results available during the investigation and are not a definitive attribution of malicious activity.
