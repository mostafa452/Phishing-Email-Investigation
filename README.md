# 🕵️‍♂️ Phishing Email Investigation & Analysis Lab

## 📋 Executive Summary
This project documents a Tier 1 SOC investigation into a suspected phishing email containing Base64-encoded HTML content. Through email header tracing, payload decoding, and threat intelligence checks, the email was analyzed for domain spoofing, suspicious relay infrastructure, and social engineering tactics.

* **Alert Category:** Suspected Phishing / Obfuscated HTML Payload
* **Analysis Tools:** MXToolbox, CyberChef, VirusTotal
* **MITRE ATT&CK Mapping:** T1566 (Phishing) & T1027 (Obfuscated Files or Information)

---

## 🔍 Step-by-Step Investigation

### 1. Email Header & Routing Analysis (MXToolbox)
Analyzed the raw email headers to trace the delivery hops and identify the originating mail server. The email originated from `fastvps-server.com` (`5.188.28.177`) and passed through `handpay.com.cn` relays before reaching Microsoft Outlook servers, triggering blacklist flags on intermediate hops.

![Email Header Analysis](1-mxtolbox_header.png)

---

### 2. Originating IP Reputation Check (VirusTotal)
Queried the originating sender IP address (`5.188.28.177`, hosted under `AS 200487 - OOO VPS` in Russia) on VirusTotal to check for known malicious activity and community reputation.

![Sender IP Reputation](2-Virustool_ip.png)

---

### 3. Payload Decoding & Content Inspection (CyberChef)
Extracted the Base64-encoded string from the email body and decoded it using **CyberChef** (`From Base64`). The decoded output revealed HTML code masquerading as a promotional prompt to install an **OKX Web3 Extension** via a Chrome Web Store link.

![CyberChef Base64 Decoding](3-Cyberchef.png)

---

### 4. Extracted URL Reputation Analysis (VirusTotal)
Inspected the embedded Chrome Web Store URL on VirusTotal to verify whether the destination link was flagged or redirected to a malicious domain.

![URL Reputation Scan](4-Virustool_url.png)

---

## 🚨 Extracted Indicators of Compromise (IOCs)

| Indicator Type | Value (Defanged) | Context / Notes |
| :--- | :--- | :--- |
| **Originating IP** | `5.188.28[.]177` | Hosted on `AS 200487 (OOO VPS)` - RU |
| **Originating Host** | `sb8b3bcb5.fastvps-server[.]com` | Initial SMTP sender in header hops |
| **Relay Domain** | `handpay.com[.]cn` (`180.168.61[.]82`) | Flagged on blacklist during hop check |
| **Embedded URL** | `hxxps://chromewebstore.google[.]com/detail/okx-wallet-dashboard/inophbikolocpigmkhllfkdkiccjpggh` | Extracted from Base64 HTML payload |

---

## 🛡️ Containment & Remediation Actions
1. **Block Suspicious Infrastructure:** Added the originating IP (`5.188.28[.]177`) and flagged relay domains to the email gateway blocklist.
2. **Enforce Email Authentication:** Verified strict enforcement of **SPF, DKIM, and DMARC** policies to reject spoofed or unauthorized VPS mail relays.
3. **User Awareness:** Advised users to verify Web3 wallet extensions directly through official sources rather than email links.
4. 
