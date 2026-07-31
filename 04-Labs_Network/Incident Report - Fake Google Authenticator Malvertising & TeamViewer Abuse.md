# Incident Report: Fake Google Authenticator Malvertising & TeamViewer Abuse

## 📝 Executive Summary
On **January 22, 2025**, a high-severity alert for malicious outbound activity was analyzed in the network traffic. The infected internal host (**10.1.17.215**) was observed establishing HTTP outbound connections over **TCP port 80** to a malicious Command & Control (C2) server on IP **5.252.153.241**, following a drive-by download via a fake Google Authenticator typosquatting domain (**authenticatoor.org**). A packet capture (`.pcap`) was analyzed to profile the compromised endpoint, track the infection chain, and map the identity of the affected user.

---

## 🔍 Investigation Details

### 🏢 Environment Characteristics
* **LAN Segment:** `10.1.17.0/24`
* **Company Domain:** `bluemoontuesday.com`
* **Active Directory Name:** `BLUEMOONTUESDAY`
* **Domain Controller:** `10.1.17.2`

---

### 🚨 Indicators of Compromise (IoCs)
* **Malicious C2 IP:** `5.252.153.241`
* **Malicious Typosquatting Domain:** `authenticatoor.org` (Redirected from `google-authenticator.burleson-a...`)
* **Initial Payloads Downloaded:** `264872` (Dropper), `29842.ps1` (PowerShell Script)
* **Abused Tools:** Portable TeamViewer (`TeamViewer`, `TV`, `pas.ps1`)
* **Traffic Pattern:** 
  * HTTP `GET` requests to `/api/file/get-file/` for payload delivery.
  * Continuous C2 beaconing via HTTP `GET /1517096937` at regular **~5-second intervals**.
  * Exfiltration/Status callback confirming persistence: `startup shortcut created; status = success;`.

---

### 🎯 Target Profile (Infected Host)
Through deep packet analysis of `DHCP`, `NBNS`, `Kerberos`, and `HTTP/TLS` protocols, the affected internal endpoint was successfully identified:

| Metric           | Value               | Protocol Source          |
| :--------------- | :------------------ | :----------------------- |
| **IP Address**   | `10.1.17.215`       | IPv4 Header / DHCP       |
| **MAC Address**  | `00:d0:b7:26:4a:74` | Ethernet II Header       |
| **Host Name**    | `DESKTOP-L8C5GSJ`   | NBNS / DHCP              |
| **User Account** | `shutcherson`       | Kerberos (`CNameString`) |
| **Full Name**    | `Steven Hutcherson` | Samr                     |

---

## 🛠️ Methodology & Analytical Steps

1. **C2 & Domain Discovery:** 
   Filtered the traffic using `dns.flags.response == 0` and `tls.handshake.extensions_server_name` to trace the initial search behavior (Bing) leading to the malicious ad redirect (`authenticatoor.org`). Isolated C2 traffic using `ip.addr == 5.252.153.241`.

2. **Host Profiling:** 
   Utilized `dhcp` and `nbns` filters to inspect broadcast traffic and confirm the assigned IP `10.1.17.215` and Hostname `DESKTOP-L8C5GSJ`.

3. **Identity Extraction:** 
   Applied a strict Kerberos filter (`kerberos.CNameString`) to capture AS-REQ authentication tickets exchanged with the Domain Controller (`10.1.17.2`), uncovering the active session belonging to user `shutcherson`.

4. **Payload Analysis & Object Extraction:** 
   Exported HTTP objects (`File -> Export Objects -> HTTP`) to extract the downloaded malicious PowerShell scripts (`29842.ps1`, `pas.ps1`) and portable TeamViewer binaries used for unauthorized remote access.

---

## 📌 Analyst Notes & Recommendations

* **Infection Chain:** Malvertising (Fake Google Authenticator) ➔ PowerShell Dropper ➔ Unauthorized Remote Access Software (TeamViewer) ➔ Startup Folder Persistence ➔ C2 Beaconing.
* **Remediation Actions:**
  1. Immediately isolate `10.1.17.215` (`DESKTOP-L8C5GSJ`) from the network to stop active C2 communication.
  2. Block IP `5.252.153.241` at the perimeter firewall.
  3. Block domain `authenticatoor.org` and related typosquatting variants at the DNS/Proxy level (DNS Sinkhole).
  4. Revoke Active Directory credentials for user `shutcherson` and terminate all active sessions.
  5. Inspect the machine's `%APPDATA%\Microsoft\Windows\Start Menu\Programs\Startup` directory to remove unauthorized execution shortcuts and wipe/reimage the asset.