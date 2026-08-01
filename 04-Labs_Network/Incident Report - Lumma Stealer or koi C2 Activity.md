
## 📝 Executive Summary

On **September 4, 2024**, at **13:32:58 UTC**, internal host **DESKTOP-RNV09AT** (user `afletcher`) was observed engaged in active Command and Control (C2) communications with malicious IP **`79.124.78.197`**. Packet capture analysis indicates the endpoint **was already compromised prior to trace initiation**, maintaining continuous HTTP GET beaconing to `/foots.php` and requesting secondary payloads/instructions via `/index.php?id=qiCuKk7U`.

## 🔍 Investigation Details

### 🏢 Environment Characteristics

- **LAN Segment:** `172.17.0.0/24`
- **Domain Controller / DNS:** `172.17.0.99`

### 🚨 Indicators of Compromise (IoCs)

- **Malicious C2 IP:** `79.124.78.197`
- **C2 Beaconing URI:** `[http://79.124.78.197/foots.php](http://79.124.78.197/foots.php)`
- **Secondary C2 Endpoint:** `[http://79.124.78.197/index.php?id=qiCuKk7U](http://79.124.78.197/index.php?id=qiCuKk7U)`
- **Traffic Pattern:** Continuous `HTTP GET` Beaconing (Lumma Stealer C2 pattern).
- **Payload Hash:** `N/A` _(Infection occurred prior to PCAP start; C2 communication executed via raw web requests without standalone binary payload downloads in trace)._

### 🎯 Target Profile (Infected Host)

Through deep packet analysis of **SAMR (`QueryUserInfo`)**, **SMB**, and **Ethernet II** protocols, the compromised internal endpoint was identified:

|**Metric**|**Value**|**Protocol Source**|
|---|---|---|
|**IP Address**|`172.17.0.17`|IPv4 Header|
|**MAC Address**|`18:3d:a2:b6:8d:c4`|Ethernet II (Src)|
|**Host Name**|`DESKTOP-RNV09AT`|SMB / NetBIOS|
|**User Account**|`afletcher`|SAMR (`QueryUserInfo`)|
|**Full Name**|`Andrew Fletcher`|SAMR (`QueryUserInfo response`)|

### 🛠️ Methodology & Analytical Steps

1. **C2 Identification:** Filtered HTTP traffic to locate outbound connections. Identified recurrent `HTTP GET` requests to `79.124.78.197/foots.php` starting from the first packets of the trace.

2. **Timeline Analysis:** Noted that C2 beaconing to `/foots.php` was active prior to the request for `/index.php?id=qiCuKk7U`, confirming pre-existing host compromise before pcap logging started.

3. **Identity Extraction:** Isolated SAMR protocol traffic (`samr`) between the victim (`172.17.0.17`) and the DC (`172.17.0.99`). Inspected `QueryUserInfo` responses (Packet 428) to safely extract the active username **`afletcher`** and display name **`Andrew Fletcher`**.


### 📌 Analyst Notes

- **Malware Family:** Lumma Stealer (Infostealer).

- **Action Plan Executed:**
1. Isolated endpoint `172.17.0.17` from LAN segment to prevent credential theft escalation or lateral movement over SMB.
2. Blocked C2 IP `79.124.78.197` at perimeter firewall level.
3. Forced password reset and session revocation for Active Directory account `afletcher`.
4. Escalated to Tier 3 / Incident Response for host re-imaging due to risks of stolen browser credentials/cookies.