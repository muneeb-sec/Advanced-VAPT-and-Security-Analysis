# Advanced-VAPT-and-Security-Analysis
Automated VAPT using OpenVAS and Manual Verification with Wireshark Packet Analysis on Metasploitable 2 target.

# Advanced VAPT and Security Analysis Project

## Project Overview
This repository contains a comprehensive Vulnerability Assessment and Penetration Testing (VAPT) project conducted on the Metasploitable 2 target machine within a host-only virtual laboratory environment. The assessment evaluates architectural flaws, validates active exploits, and performs deep network protocol analysis to demonstrate data-in-transit leakage.

---

## Cyber Security Toolset Used
* **Operating System:** Kali Linux (Attacker Machine), Metasploitable 2 (Target Machine)
* **Vulnerability Scanner:** OpenVAS (Greenbone Security Assistant)
* **Reconnaissance:** Nmap (Network Mapper)
* **Exploit Database:** Searchsploit (Exploit-DB CLI)
* **Packet Analyzer:** Wireshark

---

## Core Testing Deliverables
The project outcomes are structured into two comprehensive documentation files. Click below to view or download them directly:
1. [Download / View OpenVAS Raw Scan Report.pdf](./OpenVAS%20Raw%20Scan%20Report.pdf)
2. [Download / View Metasploitable 2 Vulnerability Assessment Report.pdf](./Metasploitable%202%20Vulnerability%20Assessment%20Report.pdf)

---

## Key Security Insights and Technical Findings

### 1. Insecure Configuration (Anonymous FTP Access)
* **Vulnerability:** The target machine permitted unauthenticated root-level directory access via the FTP protocol.
* **Verification:** Validated manually by executing an anonymous login sequence over Port 21.

### 2. Legacy and Clear-Text Protocols Exposure
Using Wireshark, active sessions were monitored to capture sensitive data streams natively across unencrypted layers:
* **FTP Sniffing:** Captured standard USER and PASS commands transmitted in cleartext ASCII format.
* **Telnet Forensics:** Extracted full remote CLI interactive session data packets over Port 23.
* **HTTP Credential Sniffing:** Extracted live database administrative credentials (`pma_username=root`) from the HTML Form URL Encoded payload layer during a web-app login request to `/phpMyAdmin/`.

---

## Disclaimer
*This repository and its content are strictly intended for educational purposes, academic assessment, and defensive security portfolio evaluation. All testing was executed within an isolated, authorized sandbox environment.*
