# Penetration Testing Report - Applied Information Assurance

**Assignment:** Penetration Testing Report  
**Author:** Dissanayake D.M.H.W  

---

## 🎯 Assignment Overview

This penetration testing report documents a comprehensive security assessment performed on Mayo Industries' infrastructure. The engagement followed a Red Team / Blue Team / Purple Team approach, simulating real-world attack scenarios and defensive monitoring.

---

## 🏢 Target Environment

**Target IP:** 192.168.56.102

**Identified Services:**
- Port 21 - vsftpd 2.3.4 (Critical - Known backdoor)
- Port 22 - OpenSSH 4.7p1 (High - Severely outdated)
- Port 23 - Telnet (Critical - Cleartext transmission)
- Port 80 - Apache HTTP 2.2.8 (High - Multiple CVEs)
- Port 139/445 - Samba (Medium)
- Port 3306 - MySQL 5.0.51a (High - Outdated + default credentials)

---

## 👥 Team Structure

### Red Team (Offensive)
- External network assessment (scanning, enumeration, exploitation)
- Internal network assessment (privilege escalation, lateral movement)
- Web application assessment (OWASP Top 10, API security)

### Blue Team (Defensive)
- Log analysis and monitoring
- SIEM alert investigation
- Security posture evaluation (firewalls, IDS/IPS, EDR)
- Incident response and recommendations

### Purple Team (Collaboration)
- Gap analysis between attacks and detections
- Improvement validation through retesting
- Process optimization recommendations

---

## 🚨 Key Findings

### Red Team - Critical Exploits

**vsftpd 2.3.4 Backdoor (CVE-2011-2523):**
- Exploited using Metasploit within seconds
- Gained root access without authentication
- CVSS Score: 10.0 (Critical)

**Weak Password Policy:**
- All passwords cracked using John the Ripper within seconds
- root:root, msfadmin:msfadmin, user:user, sys:Batman
- Accounts compromised instantly

**Lateral Movement:**
- Successfully moved from Linux server to Windows 7 workstation
- Used default credentials (Administrator:PasswOrd!)
- Full GUI access obtained via RDP

**OWASP Vulnerabilities:**
- SQL Injection on login page
- IDOR in dashboard.php
- No HTTPS enforcement
- Directory listing enabled
- Weak password policy

---

### Blue Team - Detection Gaps

- vsftpd exploit - No detection (missing signature)
- Malicious file upload - No alert (no FIM)
- Root shell access - No detection (no Linux EDR)
- Sensitive file access - No logging (audit disabled)
- Nmap port scan - Detected
- SSH brute force - Detected
- SQL injection - Detected (monitor only)

---

### Purple Team - Gap Analysis

**Critical Gaps Identified:**
- IDS missing signatures for CVE-2011-2523
- No file integrity monitoring on web servers
- No EDR deployment on Linux systems
- Audit logging disabled on Linux servers

**Gaps Closed via Validation:**
- Added custom Snort rule for vsftpd exploit detection
- Deployed OSSEC file integrity monitoring
- Enabled audit logging for privileged commands
- All critical gaps successfully validated

---

## 🛡️ Recommendations

### Critical Priority (24 Hours)
- Patch vsftpd to 3.0.5+ or disable FTP completely
- Change all default credentials immediately
- Disable Telnet service on all systems

### High Priority (48 Hours)
- Update OpenSSH to 8.0+, Apache to 2.4+, MySQL to 5.7+
- Implement strong password policy (12+ chars, complexity)
- Disable root SSH login, enforce Sudo usage

### Medium Priority (1 Week)
- Migrate Ubuntu 8.04 to 22.04 LTS
- Upgrade Windows 7 to Windows 10/11
- Disable SMB version 1
- Deploy EDR on all Linux servers

---

## 🛠️ Tools Used

- Nmap - Scanning and enumeration
- Metasploit Framework - Exploitation
- John the Ripper - Password cracking
- Hydra - Brute force attacks
- Wireshark - Network monitoring
- OSSEC - File integrity monitoring

---

## 📊 Key Metrics

- Time to exploit vsftpd: Less than 5 seconds
- Time to crack all passwords: Less than 1 second
- Mean Time to Detect (MTTD): 5 seconds
- Mean Time to Respond (MTTR): 20 seconds
- Overall Risk Rating: CRITICAL

---

## 🎥 Advanced Simulations

**Advanced TTPs Simulated:**
- Phishing simulation (fake login page)
- Persistence mechanisms (new privileged user)
- Data exfiltration preparation
- Defense evasion (history clearing)

**Zero-Day Simulation:**
- Custom SQL injection payload bypassing detection
- Unknown vulnerability scenario testing

**Automation Implemented:**
- Automated network scanning script
- Brute force automation with Hydra
- Custom SQL injection testing script
- Log monitoring script for defenders

---

## 📁 Repository Structure
