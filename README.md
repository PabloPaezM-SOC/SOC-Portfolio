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
| Incident Report                                                                                                                                                    | Category / Threat     | Key Tools / Protocols                          | Key IoCs & Techniques                                |
| :----------------------------------------------------------------------------------------------------------------------------------------------------------------- | :-------------------- | :--------------------------------------------- | :--------------------------------------------------- |
| [Fake Google Authenticator & TeamViewer Abuse](./04-Labs_Network/Incident%20Report%20-%20Fake%20Google%20Authenticator%20Malvertising%20&%20TeamViewer%20Abuse.md) | Malvertising / C2     | Wireshark, NBNS / DHCP, Kerberos, SAMR         | `authenticatoor.org`, Startup Persistence, RDP Abuse |
| [NetSupport Manager RAT Infection](./04-Labs_Network/Incident%20Report%20-%20NetSupport%20Manager%20RAT%20Infection.md)                                            | RAT / Remote Access   | Wireshark, HTTP, NBNS / DHCP                   | Remote Access Abuse, C2 Beacons                      |
| [Lumma Stealer Infostealer Activity](./04-Labs_Network/Incident%20Report%20-%20Lumma%20Stealer%20Infostealer%20Activity.md)                                        | Infostealer           | Wireshark, TLS/SNI, NBNS / DHCP                | Data Exfiltration, Typosquatting                     |
| [NetSupport RAT Activity](./04-Labs_Network/Incident%20Report%20-%20NetSupport%20RAT%20Activity.md)                                                                | RAT / C2              | Wireshark, TLS/SNI, Kerberos, SAMR             | Remote Access Abuse, C2 Beacons                      |
| [Lumma Stealer or koi C2 Activity](./04-Labs_Network/Incident%20Report%20-%20Lumma%20Stealer%20or%20koi%20C2%20Activity.md)                                        | C2 Identification     | Wireshark, TLS/SNI, NBNS / DHCP Kerberos, SAMR | C2 Beacons, Payloads                                 |
| [BITS Abuse & Direct IP C2 Activity](./04-Labs_Network/Incident%20Report%20-%20BITS%20Abuse%20&%20Direct%20IP%20C2%20Activity.md)                                  | C2 & Domain Discovery | Wireshark, Kerberos, SAMR, NBNS / DHCP         | Malicious IP, C2 Beacons, Traffic Pattern            |

### 🚨 SIEM & Detection Labs

| MITRE Technique | Attack Description                | Tooling                  | Evidence                                                                                                   |
| :-------------- | :-------------------------------- | :----------------------- | :--------------------------------------------------------------------------------------------------------- |
| **T1105**       | Ingress Tool Transfer             | Elastic SIEM / Auditbeat | [🟢 Detected](./03-Labs_reales/Elastic_SIEM/2026-04-23_Tool_Transfer_C2_Elastic_SIEM.md)                   |
| **T1053**       | Malicious Cron Task / Persistence | Elastic SIEM / Auditbeat | [🟢 Detected](2026-03-05_Malicious_Cron_Task_Detection_Elastic_SIEM.md)                                    |
| **T1110**       | SSH Brute Force                   | Elastic SIEM / Kibana    | [🟢 Detected](./03-Labs_reales/Elastic_SIEM/2026-03-05_SSH_Brute_Force_Detenction_Elastic_SIEM_UPDATE)     |
| **T1546**       | Event Triggered Execution         | Elastic SIEM / Auditbeat | [🟢 Detected](./03-Labs_reales/Elastic_SIEM/2026-03-12_Event_Triggered_Execution_Elastic_SIEM)             |
| **T1082**       | System Information Discovery      | Elastic SIEM / Auditbeat | [🟢 Detected](./03-Labs_reales/Elastic_SIEM/2026-03-12_System_Information_Discovery_detected_Elastic_SIEM) |
| **T1548**       | Sudo Abuse / Privilege Escalation | Elastic SIEM / Auditbeat | [🟢 Detected](./03-Labs_reales/Elastic_SIEM/2026-03-16_Sudo_Abuse_And_Privilege_Escalation_Elastic)        |
| **T1046**       | Nmap Scan Detection               | Elastic SIEM             | [🟢 Detected](./03-Labs_reales/Elastic_SIEM/2026-04-23_Nmap_Scan_Detection_Discovery_Elastic_SIEM)         |

---

## 🧰 Tech Stack & Toolkit

### **SIEM & Log Analysis**
`Elastic SIEM` • `Kibana` • `Auditbeat` • `Logstash`

### **Network Forensics & Packet Inspection**
* **Active Hands-on:** Wireshark, TCPDump, HTTP/DNS Inspection
* **In Learning:** TShark, Zeek (Bro)

### **Threat Intelligence & Frameworks**
* **Frameworks & Methods:** MITRE ATT&CK, IoC Extraction, Behavioral Analysis 
* **Currently Exploring / In Learning:** ANY.RUN (Interactive Sandbox), YARA Rules

---

## 📂 Portfolio Directory Structure

```text
├── 03-Labs_reales/         #Analysis & logs incidents reports
	├──Elastic_SIEM/        #SIEM analysis & logs incidents reports
		├──2026-03-05_Malicious_Cron_Task_Detection_Elastic_SIEM.md
		├──2026-03-05_SSH_Brute_Force_Detenction_Elastic_SIEM_UPDATE.md
		├──2026-03-12_Event_Triggered_Execution_Elastic_SIEM.MD
		├──2026-03-12_System_Information_Discovery_detected_Elastic_SIEM.md
		├──2026-03-16_Sudo_Abuse_And_Privilege_Escalation_Elastic.md
		├──2026-04-23_Nmap_Scan_Detection_Discovery_Elastic_SIEM.md
		└──2026-04-23_Tool_Transfer_C2_Elastic_SIEM.md
		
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