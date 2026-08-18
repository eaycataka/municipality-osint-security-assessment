# Passive OSINT & Attack Surface Security Assessment

A passive reconnaissance and external attack surface analysis conducted on a public-sector municipal web infrastructure to identify configuration flaws, end-of-life (EOL) software risks, and compliance vulnerabilities.

> **Disclaimer:** This assessment was conducted strictly using **passive OSINT methods** without active exploitation, port fuzzing, or disruption of services. All identifying details (target names, IP addresses, and domains) have been redacted/anonymized for public sharing. All findings are documented exclusively for educational and defensive risk analysis purposes.

---

## 🎯 Executive Summary

This case study evaluates the external security posture of 7+ target assets (IP addresses and related subdomains) belonging to a municipal government web infrastructure. The objective was to map public digital assets, evaluate supply-chain hosting risks, detect outdated server stacks, and assess exposure to data leaks.

### ⚠️ Key Findings

- **Critical EOL Engines:** Identified active systems running End-of-Life **PHP 5.6.x** (CVSS 9.8-class RCE risk) and legacy **OpenSSH 7.x / nginx 1.9.x** deployments.
- **Exposed Management Interfaces:** Discovered unauthenticated administrative panels, sensitive management subdomains, and exposed API bridge endpoints.
- **Email Infrastructure Risks:** Plain-text SMTP communication lacking TLS encryption and absence of enforced **DMARC policies** (`reject`/`quarantine`), posing domain spoofing risks.
- **Information Disclosure:** Unprotected administrative documents and personal data indexed via misconfigured search engine crawlers.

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

## 📊 Master Risk Matrix (Anonymized)

| Severity | Asset / Target | Vulnerability / Finding | CVSS v3 |
| :---: | :--- | :--- | :---: |
| 🔴 **CRITICAL** | Web Server (Target A) | PHP 5.6.x EOL — Remote Code Execution class | **9.8** |
| 🔴 **CRITICAL** | Municipal Web Portal (Target B) | OpenSSH 7.x PKCS#11 RCE | **9.8** |
| 🔴 **CRITICAL** | Municipal Web Portal (Target B) | Legacy nginx 1.9.x Use-After-Free | **9.8** |
| 🔴 **CRITICAL** | Mail Infrastructure (Target C) | Exposed critical management subdomains (admin/DB panels) | N/A |
| 🟠 **HIGH** | Mail Server (Target C) | Unencrypted SMTP (Missing TLS) & Non-enforced DMARC | N/A |
| 🟡 **MEDIUM** | API Server (Target D) | Wildcard CORS Header (`Access-Control-Allow-Origin: *`) | N/A |
| 🟡 **MEDIUM** | Main Domain (Target E) | Missing Security Headers (`Permissions-Policy`, `Referrer-Policy`) | N/A |

*Note: Specific IP addresses, domain names, and the identity of the assessed municipality have been withheld from this public version. Full technical detail was documented separately for coursework evaluation purposes only.*

---

## 💡 Strategic Improvement Roadmap

1. **Patch & Modernize:** Upgrade legacy engines (PHP to 8.2+, modern OpenSSH, patched nginx).
2. **Access Control (Zero-Trust):** Restrict management panels and SSH ports behind corporate VPN/IP whitelisting.
3. **Email Protocol Hardening:** Enforce strict DMARC/DKIM/SPF validation and mandate TLS across all mail transfer agents.
4. **Data Minimization:** Implement `robots.txt` disallow policies and redact sensitive data from public document directories.

---

## 📄 About This Repository

This repository presents an anonymized summary of a passive OSINT and attack-surface assessment completed as part of a university cybersecurity coursework project. Identifying details of the assessed organization have been removed. The original full report, containing target-specific technical detail, was submitted for academic evaluation only and is not published here.
