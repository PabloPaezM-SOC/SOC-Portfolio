
## 📝 Executive Summary

On August 14, 2024, a high-severity signature hit for suspicious outbound BITS transfer and Direct-IP C2 traffic was detected in the SIEM. The infected internal host was observed establishing outbound connections over TCP port 80 to the malicious Command & Control (C2) server hosting the domain `quote.checkfedexexp.com` on the IP address `104.21.55.70` and directly to `72.5.43.29`. A packet capture (pcap) was analyzed to profile the compromised endpoint and map the identity of the affected user.

## 🔍 Investigation Details

### 🏢 Environment Characteristics

- **LAN Segment:** 10.8.15.0/24
- **Domain Controller:** 10.8.15.4


### 🚨 Indicators of Compromise (IoCs)

- **Malicious IP / C2 Server:** `72.5.43.29` (C2 / BITS payload host), `104.21.55.70` (Stager delivery host)
- **Malicious Domain:** `quote.checkfedexexp.com`
- **Traffic Pattern:** Initial HTTP GET request to `[quote.checkfedexexp.com/managements](https://quote.checkfedexexp.com/managements)?...` (2.7 MB payload), followed by `Microsoft BITS/7.8` HTTP GET request targeting `72.5.43.29/data/0f60a3e7baecf2748b1c8183ed37d1e4` (159 KB binary), and continuous HTTP GET/POST C2 beaconing directly to `72.5.43.29`.

### 🎯 Target Profile (Infected Host)

Through deep packet analysis of the `http`, `nbns`, `kerberos`, and `samr` protocols, the affected internal endpoint was successfully identified:

| **Metric**       | **Value**           | **Protocol Source**    |
| ---------------- | ------------------- | ---------------------- |
| **IP Address**   | `10.8.15.133`       | IPv4 Header            |
| **MAC Address**  | `00:1c:bf:03:54:82` | Ethernet II            |
| **Host Name**    | `DESKTOP-H8ALZBV`   | NBNS / DHCP            |
| **User Account** | `plucero`           | Kerberos (CNameString) |
| **Full Name**    | `pierce lucero`     | SAMR / LDAP            |

### 🛠️ Methodology & Analytical Steps

1. **C2 & Domain Discovery:** Filtered the traffic using `ip.addr == 72.5.43.29` and `http.request` to locate callback beacons, identify the secondary payload download (`/data/0f60a3e7baecf2748b1c8183ed37d1e4`), and trace the initial delivery domain `quote.checkfedexexp.com`.

2. **Host Profiling:** Utilized the `nbns` filter (`DESKTOP-H8ALZBV<20>`) to isolate NetBIOS name registration traffic, accurately mapping internal source IP `10.8.15.133` to its corporate computer asset name.

3. **Identity Extraction:** Applied a strict Kerberos filter (`kerberos.CNameString`) to capture authentication tickets exchanged with Domain Controller `10.8.15.4`, uncovering the active user account session (`plucero`).

4. **Deep Verification:** Inspected the remote SAMR protocol structures (`samr` / DCERPC) via payload text string search to safely retrieve the definitive full display name of the targeted employee (`pierce lucero`).


### 📌 Analyst Notes

This write-up documents the baseline identification of a network asset compromise involving LOLBin abuse (Microsoft BITS). The initial executable downloaded via `quote.checkfedexexp.com` leveraged the native Windows BITS service (`svchost.exe`) to bypass local security controls and fetch a secondary 159 KB payload from `72.5.43.29`. Recommended remediation steps include isolating `10.8.15.133`, revoking active Kerberos tickets for account `plucero`, resetting user credentials, and implementing SIEM detection rules for outbound BITS connections targeting direct IP addresses without prior DNS resolution.