# Enterprise Incident Response Plan (IRP)

**Organization:** FinSecure Technologies Pvt. Ltd. (Hypothetical Enterprise)  
**Document Version:** 1.0  
**Effective Date:** 13-12-2026  
**Author:** Krishan Kumar (Information Security Analyst)  
**Framework Alignment:** NIST SP 800-61 Rev. 2 & NIST CSF  

---

## 1. Purpose & Scope
This Incident Response Plan (IRP) establishes a structured, repeatable process to detect, contain, eradicate, and recover from cybersecurity incidents affecting **FinSecure Technologies**' endpoints, servers, cloud infrastructure, and customer data. It applies to all employees, contractors, IT administrators, and third-party vendors.

---

## 2. CSIRT Roles & Responsibilities

| Role | Primary Responsibilities |
| :--- | :--- |
| **Incident Commander (CISO / IR Lead)** | Overall incident authority, severity classification, executive briefings, and approval of major containment actions (e.g., network shutdown). |
| **SOC Analysts (Tier 1 & Tier 2)** | Continuous SIEM/EDR monitoring, alert triage, log analysis, IoC extraction, and initial host isolation. |
| **Threat Intelligence & Forensics Lead** | Malware reverse engineering, memory/disk forensic preservation, root cause analysis, and MITRE ATT&CK mapping. |
| **IT Infrastructure & Network Admin** | Firewall rule updates, Active Directory account resets, system patching, and clean backup restoration. |
| **Legal & Compliance Officer** | Regulatory breach notification assessment (CERT-In 6-hour reporting rule / GDPR), law enforcement liaison, and evidence chain-of-custody review. |
| **Corporate Communications / PR** | Internal employee advisories, customer notifications, and media statements. |

---

## 3. Incident Severity & Escalation Matrix

| Severity Level | Definition & Business Impact | Initial Response SLA | Escalation Path |
| :--- | :--- | :--- | :--- |
| **SEV-1 (Critical)** | Active ransomware, confirmed data exfiltration, core production outage, or Domain Admin compromise. | **15 Minutes** | Immediate notification to Incident Commander, CISO, Legal, and CEO. |
| **SEV-2 (High)** | Targeted spear-phishing compromise, malware infection on single server, or active DDoS degradation. | **30 Minutes** | Escalate to IR Lead, SOC Tier 2, and IT Infrastructure Lead. |
| **SEV-3 (Medium)** | Blocked malware delivery, isolated policy violation, or suspicious port scanning activity. | **2 Hours** | Handled by SOC Tier 1/Tier 2; logged in daily summary. |
| **SEV-4 (Low)** | False positives, commodity spam, or informational reconnaissance scans. | **24 Hours** | Documented and closed within SOC ticketing queue. |

---

## 4. NIST Incident Handling Lifecycle Procedures

### Phase 1: Preparation
* Maintain updated asset inventories, network topology diagrams, and offline immutable backups (3-2-1 backup strategy).
* Deploy centralized SIEM, EDR, and email security gateways with tested alerting rules.
* Conduct quarterly tabletop exercises and phishing simulations.

### Phase 2: Detection & Analysis
* **Triage:** Validate SIEM/EDR alerts or employee reports to filter false positives.
* **Scoping:** Determine affected hosts, compromised user accounts, entry vectors, and Indicators of Compromise (IoCs).
* **Documentation:** Open an incident ticket with an accurate UTC/IST timeline and preserve volatile forensic evidence (RAM dumps, logs) before altering systems.

### Phase 3: Containment, Eradication & Recovery
* **Short-Term Containment:** Isolate compromised endpoints via EDR, disable compromised AD accounts, revoke active OAuth/session tokens, and block C2 IPs/domains at the firewall.
* **Eradication:** Remove malware binaries, delete unauthorized scheduled tasks/registry persistence keys, and patch the exploited vulnerability.
* **Recovery:** Restore affected systems from verified clean backups, reset passwords/MFA, and enforce **72-hour heightened SIEM monitoring** before returning systems to full production.

### Phase 4: Post-Incident Activity (Lessons Learned)
* Hold a blameless Post-Incident Review within **5 business days** of incident closure.
* Update SIEM correlation rules, firewall policies, and this IRP document based on identified gaps.

---

## 5. Incident-Specific Response Playbooks

### Playbook A: Ransomware Outbreak
1. Immediately disconnect affected hosts from network/Wi-Fi (do **not** power off machines to preserve encryption keys in RAM).
2. Disable SMB (`445/tcp`) and RDP (`3389/tcp`) lateral movement paths across internal VLANs.
3. Identify ransomware variant via ransom note/file extension and check for known decryptors.
4. Rebuild wiped hosts from clean golden images and restore data from offline immutable backups.

### Playbook B: Phishing & Credential Compromise
1. Extract sender IP, domain, and malicious URLs from email headers.
2. Purge the phishing email from all enterprise mailboxes via Email Gateway quarantine.
3. Force password reset, revoke active sessions, and re-enroll MFA for users who clicked or submitted credentials.

### Playbook C: Unauthorized Data Breach / Exfiltration
1. Block destination exfiltration IPs/cloud storage endpoints at the egress proxy/firewall.
2. Capture NetFlow/PCAP logs to quantify the exact volume and sensitivity of exfiltrated records.
3. Notify Legal & Compliance immediately to meet mandatory regulatory reporting deadlines (e.g., CERT-In within 6 hours).

---

## 6. Communication Protocols
* **Out-of-Band Channels:** Use encrypted secondary messaging (Signal / dedicated Emergency Bridge) if corporate email or chat servers are compromised.
* **Need-to-Know Confidentiality:** Restrict incident details strictly to authorized CSIRT personnel until official clearance is issued by Legal and Executive Leadership.
* **External Reporting:** All external disclosures to regulators, customers, or law enforcement must be approved jointly by the CISO and Legal Counsel.
