# 🛡️ SOC & Threat Hunting Portfolio — Pablo Ignacio Páez Miranda

> **Blue Team Analyst** focused on SIEM detection, Network Forensics, Incident Response, and Threat Hunting.

---

## 👤 About Me
Cybersecurity enthusiast and Blue Team practitioner. I document real-world incident simulations, network traffic analysis, and SIEM rule validation using industry-standard frameworks like **MITRE ATT&CK** and **NIST SP 800-61**.

* 🔍 **Focus Areas:** Network Analysis (Wireshark/Zeek), SIEM & Detection (Elastic/Kibana), Endpoint Forensics & Artifact Analysis.
* 🛠️ **Methodology:** Root Cause Analysis, IoC Extraction, and Remediation Reporting.

---

## 🔬 Featured Incident Reports & Labs

### 🌐 Network Forensics & PCAP Analysis (`04-Labs_Network`)
| Incident Report | Category / Threat | Key Tools / Protocols | Key IoCs & Techniques |
| :--- | :--- | :--- | :--- |
| [Fake Google Authenticator & TeamViewer Abuse](./04-Labs_Network/Incident%20Report%20-%20Fake%20Google%20Authenticator%20Malvertising.md) | Malvertising / C2 | Wireshark, DHCP, Kerberos, SAMR | `authenticatoor.org`, Startup Persistence, RDP Abuse |
| [NetSupport Manager RAT Infection](./04-Labs_Network/Incident%20Report%20-%20NetSupport%20Manager%20RAT%20Infection.md) | RAT / Remote Access | Wireshark, HTTP, DNS | Remote Access Abuse, C2 Beacons |
| [Lumma Stealer Infostealer Activity](./04-Labs_Network/Incident%20Report%20-%20Lumma%20Stealer%20Infostealer%20Activity.md) | Infostealer | Wireshark, TLS/SNI, DNS | Data Exfiltration, Typosquatting |

### 🚨 SIEM & Detection Labs
| MITRE Technique | Attack Description | Tooling | Detection Status |
| :--- | :--- | :--- | :---: |
| **T1105** | Ingress Tool Transfer | Elastic SIEM / Auditbeat | 🟢 Detected |
| **T1053** | Malicious Cron Task / Persistence | Elastic SIEM / Auditbeat | 🟢 Detected |
| **T1110** | SSH Brute Force Attempt | Elastic SIEM / Kibana | 🟢 Detected |

---

## 🧰 Tech Stack & Toolkit

### **SIEM & Log Analysis**
`Elastic SIEM` • `Kibana` • `Auditbeat` • `Logstash`

### **Network Forensics & Packet Inspection**
* **Active Hands-on:** Wireshark, TCPDump, HTTP/DNS Inspection
* **Currently Exploring / In Learning:** TShark, Zeek (Bro)

### **Threat Intelligence & Frameworks**
* **Frameworks & Methods:** MITRE ATT&CK, IoC Extraction, Behavioral Analysis 
* **Currently Exploring / In Learning:** ANY.RUN (Interactive Sandbox), YARA Rules

---

## 📂 Portfolio Directory Structure

```text
├── 03-Labs_reales/         #Analysis & logs incidents reports
	├──Elastic_SIEM/        #SIEM analysis & logs incidents reports
	└──LetsDefend/           #Letsdefend practice and analysis.
	
├── 04-Labs_Network/       # Network analysis & PCAP incident reports
	├──Incident Report - BITS Abuse & Direct IP C2 Activity
	├──Incident Report - Fake Google Authenticator Malversiting & Abuse
	├──Incident Report - Lumma Stealer Infostealer Activity
	├──Incident Report - Lumma Stealer or koi C2 Activity
	├──Incident Report - NetSupport Manager RAT Infection
	└──Incident Report - NetSupport RAT Activity
	
├── 05-Scripts_Automation/  # Helper scripts (Python/Bash) for SOC triage
	└──Script_Filtro_emails
	
└── 06-Templates/           # Standardized Incident & Alert templates