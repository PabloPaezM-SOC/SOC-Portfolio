# Incident Report: [Malware/Threat Name] Activity

## 📝 Executive Summary
On [Date], a high-severity signature hit for **[Signature Name]** was detected in the SIEM. The infected internal host was observed establishing outbound connections over TCP port [Port] to the malicious Command & Control (C2) server hosting the domain `[Malicious Domain]` on the IP address `[Malicious IP]`. A packet capture (pcap) was analyzed to profile the compromised endpoint and map the identity of the affected user.

---

## 🔍 Investigation Details

### 🏢 Environment Characteristics
* **LAN Segment:** `[LAN Subnet, e.g., 10.1.21.0/24]`
* **Domain:** `[Company Domain]`
* **Active Directory Name:** `[AD Name]`
* **Domain Controller:** `[DC IP]` (`[DC Hostname]`)

### 🚨 Indicators of Compromise (IoCs)
* **Malicious IP / C2 Server:** `[Malicious IP]`
* **Malicious Domain:** `[Malicious Domain]`
* **Traffic Pattern:** [e.g., HTTP POST requests / DNS Beaconing] targeting `[Malicious URI/Path]` ([Brief traffic description]).

---

## 🎯 Target Profile (Infected Host)

Through deep packet analysis of the `[Protocols used, e.g., http, nbns, kerberos, samr]` protocols, the affected internal endpoint was successfully identified:

| Metric | Value | Protocol Source |
| :--- | :--- | :--- |
| **IP Address** | `[Infected IP]` | IPv4 Header |
| **MAC Address** | `[Infected MAC]` | Ethernet II |
| **Host Name** | `[Infected Hostname]` | NBNS / DHCP |
| **User Account** | `[User Account]` | Kerberos (CNameString) |
| **Full Name** | `[User Full Name]` | SAMR / LDAP |

---

## 🛠️ Methodology & Analytical Steps

* **C2 & Domain Discovery:** Filtered traffic using `ip.addr == [Malicious IP]` and `[http.request / tls.handshake.type == 1]` to locate initial callback beacons, trace domain resolution, and expose associated web objects or URI paths.

* **Protocol & Behavior Analysis:** Inspected request headers, User-Agent strings, and transport patterns to identify anomalous behavior, non-standard traffic, or the abuse of native system utilities / LOLBins (e.g., `Microsoft BITS`, `curl`, `PowerShell`).

* **Artifact Extraction & Hashing:** Utilized Wireshark's `File -> Export Objects -> [HTTP / SMB]` to isolate downloaded malicious binaries/payloads and generated cryptographic hashes via Linux CLI (`sha256sum` / `hashid`) for threat intelligence cross-referencing.
  (If the lab or exercise need to comfirm a binary)

* **Host Profiling:** Utilized the `nbns` [or `dhcp`] filter to isolate name registration traffic, accurately mapping internal source IP `[Infected IP]` and MAC address `[Infected MAC]` to corporate asset `[Infected Hostname]`.

* **Identity Extraction:** Applied a strict Kerberos filter (`kerberos.CNameString`) to capture authentication tickets exchanged with Domain Controller `[DC IP]`, uncovering active user account session `[User Account]`.

* **Deep Verification:** Inspected remote SAMR protocol structures [or LDAP queries] via payload text string search to safely retrieve the definitive full display name of targeted employee `[User Full Name]`.
---
### 📌 Analyst Notes
*This write-up documents the baseline identification of a network asset compromise. [Add custom notes about the specific malware behavior or recommended remediation steps here].*