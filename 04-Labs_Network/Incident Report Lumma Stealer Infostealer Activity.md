
## 📝 Executive Summary
On January 31, 2026, a high-severity signature hit for **Lumma Stealer Victim Fingerprinting Activity** was detected in the SIEM. The infected internal host was observed establishing outbound HTTP connections over TCP port 80 to the malicious Command & Control (C2) server hosting the domain `whitepepper.su` on the IP address `153.92.1.49`. A packet capture (pcap) was analyzed to profile the compromised endpoint and map the identity of the affected user.

---

## 🔍 Investigation Details

### 🏢 Environment Characteristics
* **LAN Segment:** `10.1.21.0/24`
* **Domain:** `win11office.com`
* **Active Directory Name:** `WIN11OFFICE`
* **Domain Controller:** `10.1.21.2` (`WIN-LU4L24X3UB7`)

### 🚨 Indicators of Compromise (IoCs)
* **Malicious IP / C2 Server:** `153.92.1.49`
* **Malicious Domain:** `whitepepper.su`
* **Traffic Pattern:** HTTP POST requests targeting `/api/set_agent?id=3BF67EC05320C5729578BE4C0ADF174C...` (Exfiltration and fingerprinting beacon behavior).

---

## 🎯 Target Profile (Infected Host)

Through deep packet analysis of the `http`, `nbns`, `kerberos`, and `samr` protocols, the affected internal endpoint was successfully identified:

| Metric | Value | Protocol Source |
| :--- | :--- | :--- |
| **IP Address** | `10.1.21.58` | IPv4 Header |
| **MAC Address** | `00:21:5d:c8:0e:f2` | Ethernet II |
| **Host Name** | `DESKTOP-ES9F3ML` | NBNS |
| **User Account** | `gwyatt` | Kerberos (CNameString) |
| **Full Name** | `Gabriel Wyatt` | SAMR (samr_UserInfo21) |

---

## 🛠️ Methodology & Analytical Steps

1. **C2 & Domain Discovery:** Filtered the traffic using the malicious IP `ip.addr == 153.92.1.49` and exported HTTP objects. Discovered a series of structured requests targeting the malicious domain `whitepepper.su`, confirming the active infection vector.
2. **Host Profiling:** Utilized the `nbns` filter to capture NetBIOS name registration traffic, mapping the source IP `10.1.21.58` to the specific workstation name `DESKTOP-ES9F3ML`.
3. **Identity Extraction:** Applied a strict Kerberos filter to isolate active user account sessions (`gwyatt`) communicating with the domain controller.
4. **Deep Verification:** Inspected remote SAMR protocol structures via string search to retrieve the definitive display name matching the employee ID (`Gabriel Wyatt`), confirming the human target behind the compromised credentials.

---
### 📌 Analyst Notes
*This write-up documents an active Lumma Stealer infection. Infostealers pose a severe threat as they immediately target and exfiltrate browser-stored credentials, session cookies, and local crypto wallets. Immediate credential revocation for Gabriel Wyatt is highly recommended.*


![[Pasted image 20260706011110.png]]

![[Pasted image 20260706011138.png]]
![[Pasted image 20260706011151.png]]
![[Pasted image 20260706011232.png]]