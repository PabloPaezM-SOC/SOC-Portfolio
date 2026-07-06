# 🌐 Traffic Analysis & Malware Hunting Labs

Welcome to my network security repository! This section is dedicated exclusively to **Deep Packet Inspection (DPI)**, malware analysis, and threat hunting inside network traffic. 

Here, I document real-world incident response scenarios by analyzing packet captures (`.pcap` / `.pcapng`) from the renowned security platform **[Malware Traffic Analysis](https://www.malware-traffic-analysis.net/)**.

---

## 🛠️ Core Skills & Protocols Covered

Through these labs, I actively analyze and hunt threats across key enterprise protocols:
*   **DNS:** Identifying Command & Control (C2) domains, beaconing frequencies, and malicious data exfiltration.
*   **Kerberos & SAMR:** Mapping Active Directory identities, extracting user account names (`CNameString`), and correlating them with full employee names to profile victims.
*   **NBNS & DHCP:** Fingerprinting compromised assets, identifying internal hostnames, and locating exact target endpoints.
*   **HTTP/HTTPS:** Reconstructing attack chains, tracking malicious payloads, and carving out HTTP objects (Malware/RATs).

---

## 📁 Repository Structure

Each laboratory is organized in its own dedicated workspace to ensure historical tracking and scannability:

```text
📂 03_Labs_Network
 ┣ 📂 [Date]-[Malware_Name]_Analysis  <-- Individual Case Workspace
 ┃ ┣ 📜 incident-report.md           <-- Deep Technical Write-up
 ┃ ┗ 📂 images                       <-- Wireshark Proof & Visual Evidences
 ┗ 📜 README.md                      <-- You are here