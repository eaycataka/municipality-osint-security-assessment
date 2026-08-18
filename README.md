# Passive OSINT & Attack Surface Security Assessment

A passive reconnaissance and external attack surface analysis conducted on a public municipality infrastructure to identify configuration flaws, end-of-life (EOL) software risks, and compliance vulnerabilities.

> **Disclaimer:** This assessment was conducted strictly using **passive OSINT methods** without active exploitation, port fuzzing, or disruption of services. All findings are documented exclusively for educational and defensive risk analysis purposes.

---

## 🎯 Executive Summary
This case study evaluates the external security posture of 7+ target IP addresses and related subdomains. The objective was to map public digital assets, evaluate supply-chain hosting risks, detect outdated server stacks, and assess exposure to data leaks.

### ⚠️ Key Findings
* **Critical EOL Engines:** Identified active systems running End-of-Life **PHP 5.6.40** (CVSS 9.8 - RCE) and legacy **OpenSSH 7.4 / nginx 1.9.9** deployments.
* **Exposed Management Interfaces:** Discovered unauthenticated administrative panels, subdomains (`panel`, `cpanel`, `mysql`), and sensitive API bridge endpoints.
* **Email Infrastructure Risks:** Plain-text SMTP communication lacking TLS encryption and absence of enforced **DMARC policies** (`reject`/`quarantine`), posing domain spoofing risks.
* **Information Disclosure:** Unprotected administrative decisions and personal data (signatures/names) indexed via misconfigured search engine crawlers.

---

## 🛠️ Reconnaissance Methodology & Tooling
The intelligence lifecycle incorporated OSINT cross-referencing across multi-source intelligence platforms:

| Category | Tools / Services Used |
| :--- | :--- |
| **Search Engines & Threat Intel** | Shodan, Censys, AlienVault OTX, VirusTotal, AbuseIPDB |
| **DNS & Subdomain Discovery** | DNSDumpster, crt.sh, DNStwist, nslookup |
| **Web & Header Fingerprinting** | SecurityHeaders.com, WhatRuns, Wappalyzer, ImmuniWeb |
| **Historical Footprint & Dorking** | Wayback Machine (Archive.org), Google Dorks, GitHub Public Search |

---

## 📊 Master Risk Matrix

| Severity | Asset / Target | Vulnerability / Finding | CVSS v3 |
| :---: | :--- | :--- | :---: |
| 🔴 **CRITICAL** | Web Server (`212.174.5.157`) | PHP 5.6.40 EOL (CVE-2019-9023, CVE-2019-9020) | **9.8** |
| 🔴 **CRITICAL** | e-Belediye (`195.175.104.206`) | OpenSSH 7.4 PKCS#11 RCE (CVE-2023-38408) | **9.8** |
| 🔴 **CRITICAL** | e-Belediye (`195.175.104.206`) | Legacy nginx 1.9.9 Use-After-Free (CVE-2016-0746) | **9.8** |
| 🔴 **CRITICAL** | Mail Subdomains (`88.255.13.83`) | Exposed critical subdomains (`panel`, `mysql`, `cpanel`) | N/A |
| 🟠 **HIGH** | Mail Server (`88.255.13.83`) | Unencrypted SMTP (Missing TLS) & Non-enforced DMARC | N/A |
| 🟡 **MEDIUM** | API Server (`212.174.5.153`) | Wildcard CORS Header (`Access-Control-Allow-Origin: *`) | N/A |
| 🟡 **MEDIUM** | Main Domain (`altieylul.bel.tr`) | Missing Security Headers (`Permissions-Policy`, `Referrer-Policy`) | N/A |

---

## 💡 Strategic Improvement Roadmap
1. **Patch & Modernize:** Upgrade legacy engines (PHP to 8.2+, modern OpenSSH, patched nginx).
2. **Access Control (Zero-Trust):** Restrict management panels and SSH ports behind corporate VPN/IP Whitelisting.
3. **Email Protocol Hardening:** Enforce strict DMARC/DKIM/SPF validation and mandate TLS across all mail transfer agents.
4. **Data Minimization:** Implement `robots.txt` disallow policies and redact sensitive data from public document directories.

---

## 📄 Full Report
For the in-depth technical analysis and step-by-step breakdown across all analyzed IP addresses, view the [Full OSINT Report (PDF)](./OSINT_Full_Report.pdf).
