
## 📝 Executive Summary

On **November 26, 2024**, a high-severity signature hit for **NetSupport RAT** was detected in the SIEM. The infected internal host was observed establishing outbound connections over TCP port **80** to the malicious Command & Control (C2) server hosting the domain **`modandcrackedapk.com`** on the IP address **`194.180.191.64`**. A packet capture (pcap) was analyzed to profile the compromised endpoint and map the identity of the affected user.

## 🔍 Investigation Details

### 🏢 Environment Characteristics

- **LAN Segment:** `10.11.26.0/24`
- **Domain:** Active Directory Environment
- **Domain Controller:** `10.11.26.3`

### 🚨 Indicators of Compromise (IoCs)

- **Malicious IP / C2 Server:** `194.180.191.64`
- **Malicious Domain:** `modandcrackedapk.com` (`193.42.38.139`)
- **Traffic Pattern:** Continuous `HTTP POST` requests targeting `[http://194.180.191.64/fakeurl.htm](http://194.180.191.64/fakeurl.htm)` (Active C2 Beaconing and Telemetry Exfiltration).
- **Secondary / Geo Infrastructure:** `geo.netsupportsoftware.com` (`104.26.1.231`) via `GET /location/loca.asp`.
- **Payload Hash:** `N/A` _(Initial delivery occurred over an encrypted HTTPS/TLSv1.3 session)._

### 🎯 Target Profile (Infected Host)

Through deep packet analysis of the **MDNS, LLMNR, SAMR, and Ethernet II** protocols, the affected internal endpoint was successfully identified:

|**Metric**|**Value**|**Protocol Source**|
|---|---|---|
|**IP Address**|`10.11.26.183`|IPv4 Header|
|**MAC Address**|`d0:57:7b:ce:fc:8b`|Ethernet II (Src)|
|**Host Name**|`DESKTOP-B8TQK49`|LLMNR / MDNS|
|**User Account**|`oboomwald`|SAMR (`QueryUserInfo`)|
|**Full Name**|`Oliver Q. Boomwald`|SAMR (`QueryUserInfo response`)|

### 🛠️ Methodology & Analytical Steps

1. **C2 & Domain Discovery:** Filtered the traffic using `ip.addr == 10.11.26.183 && (http.request || tls.handshake.type == 1)` to locate initial callbacks to `modandcrackedapk.com` at `01:50:16 UTC`, followed by active HTTP POST beaconing to `194.180.191.64/fakeurl.htm`.
    
2. **Host Profiling:** Utilized LLMNR and MDNS filters (`llmnr || mdns`) to isolate name resolution queries originating from `10.11.26.183`, accurately mapping the IP to hostname **`DESKTOP-B8TQK49`**.
    
3. **Identity Extraction:** As DHCP packets were not present, pivoted to inspect Active Directory traffic using the **SAMR** protocol (`samr`).
    
4. **Deep Verification:** Inspected the `QueryUserInfo response` (Packet 355) payload structures to retrieve the definitive username **`oboomwald`** and display name **`Oliver Q. Boomwald`**.
    

### 📌 Analyst Notes

This write-up documents the baseline identification of a network asset compromise by **NetSupport Manager RAT** via malvertising (`modandcrackedapk.com`).

**Containment & Remediation Actions Taken:**

- **Network Isolation:** Host `10.11.26.183` was isolated from the local network segment to prevent lateral movement toward DC (`10.11.26.3`).
- **Perimeter Blocking:** IP `194.180.191.64` and domain `modandcrackedapk.com` were blacklisted at Firewall/Proxy level.
- **Identity Protection:** Triggered an immediate Active Directory password reset for user account `oboomwald`.
- **Escalation:** Escalated to Tier 3 / DFIR team for host-based persistence removal (registry/scheduled tasks) and endpoint remediation.


![[2026-08-01 02-43-46.png]]

![[2026-08-01 02-55-38.png]]

![[2026-08-01 02-55-18.png]]

![[2026-08-01 03-22-36.png]]

