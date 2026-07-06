

## 📝 Executive Summary
On February 28, 2026, at 19:55 UTC, a signature hit for **NetSupport Manager RAT** was detected in the SIEM originating from an internal host communicating with the malicious external IP `45.131.214.85` over TCP port 443. A packet capture (pcap) was analyzed to identify and profile the infected asset.

---

## 🔍 Investigation Details

### 🏢 Environment Characteristics
* **LAN Segment:** `10.2.28.0/24`
* **Domain:** `easyas123.tech`
* **Active Directory Name:** `EASYAS123`
* **Domain Controller:** `10.2.28.2` (`EASYAS123-DC`)

### 🚨 Indicators of Compromise (IoCs)
* **Malicious IP / C2 Server:** `45.131.214.85`
* **Traffic Pattern:** HTTP POST requests targeting `http://45.131.214.85/fakeurl.htm` (Beaconing behavior).

---

## 🎯 Target Profile (Infected Host)

Through deep packet analysis of the `nbns`, `kerberos`, and `samr` protocols, the affected internal endpoint was successfully identified:

| Metric           | Value               | Protocol Source        |
| :--------------- | :------------------ | :--------------------- |
| **IP Address**   | `10.2.28.88`        | IPv4 Header            |
| **MAC Address**  | `00:19:d1:b2:4d:ad` | Ethernet II            |
| **Host Name**    | `DESKTOP-TEYQ2NR`   | NBNS                   |
| **User Account** | `brolf`             | Kerberos (CNameString) |
| **Full Name**    | `Becka Rolf`        | SAMR (samr_UserInfo21) |

---

## 🛠️ Methodology & Analytical Steps

1. **Traffic Isolation:** Filtered the pcap using `ip.addr == 45.131.214.85` to map out the TCP 3-Way Handshake and locate the internal IP address (`10.2.28.88`) establishing connections to the Command & Control (C2) server.
2. **Host Profiling:** Utilized the `nbns` filter to capture NetBIOS registration broadcasts and extract the exact workstation name (`DESKTOP-TEYQ2NR`).
3. **Identity Extraction:** Applied a strict Kerberos filter to isolate active user account sessions (`brolf`). 
4. **Deep Verification:** Inspected remote SAMR protocol structures to retrieve the definitive display name matching the employee ID (`Becka Rolf`), correcting initial baseline assumptions through precise payload inspection.

---
### 📌 Analyst Notes
*This write-up serves as a reference for handling Remote Access Trojans (RATs) that abuse port 443/HTTPS to disguise interactive callback beacons within standard web traffic.*

![[Pasted image 20260706001903.png]]