# Linux Log Analysis & Anomaly Detection (SOC Tier 1 Lab)

![Domain](https://img.shields.io/badge/Domain-SOC%20Tier%201%20%2F%20Blue%20Team-blue)
![OS](https://img.shields.io/badge/OS-Linux-yellow)
![Workflow](https://img.shields.io/badge/Focus-Incident%20Triage%20%26%20Detection-green)

## 📌 Overview

This repository presents a practical Blue Team / SOC Tier 1 workflow for triaging Linux authentication and web server logs, identifying suspicious patterns (brute-force attempts, enumeration/scanning, and malformed requests), building an incident timeline, and documenting containment recommendations.

> **Scope & Disclaimer:** Built around sanitized lab exercises and reproducible CLI workflows for portfolio and interview preparation. No real production systems or personal data are included.

---

## 🎯 SOC Triage Objectives

- Correlate source IPs, timestamps, HTTP status codes, and authentication outcomes across log sources.
- Separate benign operational traffic from high-signal indicators of compromise (IoCs).
- Produce a concise escalation summary suitable for Tier 2 handoff or ticket documentation.

---

## 🗂️ Log Sources & CLI Toolkit

| Log / Artifact | Primary Signal | Typical Commands |
| :--- | :--- | :--- |
| **Auth / SSH Logs** (`auth.log` / `secure`) | Repeated failed logins, invalid users, successful post-burst auth | `grep`, `awk`, `sort`, `uniq -c` |
| **Web Access Logs** (`access.log`) | Path enumeration, spikes in `404`/`403`/`500`, suspicious user agents | `cut`, `grep -E`, `head`, `tail` |
| **Network Snapshots** | Connection bursts, port/service probing context | `tcpdump`, `ss` |

---

## 🧪 Reproducible Investigation Workflow

### 1. Baseline & Volume Check
Verify file integrity, line counts, and active time windows before filtering.

```bash
wc -l sample_auth.log sample_access.log
head -n 20 sample_auth.log
```

### 2. SSH Brute-Force & Credential Stuffing Triage
Extract failed authentication attempts, group by source IP, and check whether any offending IP later succeeded.

```bash
grep -i "Failed password" sample_auth.log \
  | awk '{print $(NF-3)}' \
  | sort | uniq -c | sort -nr

grep -i "Accepted password" sample_auth.log
```

### 3. Web Enumeration & Status Code Spikes
Spot automated directory probes or abnormal error ratios.

```bash
awk '$9 ~ /^(401|403|404|500)$/' sample_access.log \
  | awk '{print $1, $9}' \
  | sort | uniq -c | sort -nr | head -n 15
```

### 4. Timeline & IOC Extraction
Build a chronological snapshot for the highest-volume source IP prior to escalation.

```bash
grep "<SUSPICIOUS_IP>" sample_auth.log sample_access.log | sort
```

---

## 🚨 Sample Triage Matrix (Escalation Format)

| Indicator | Category | Confidence | Recommended Action |
| :--- | :--- | :--- | :--- |
| High-frequency `Failed password` from one IP | Brute-force / Spraying | Medium–High | Block at edge/host firewall; verify MFA & account lockouts |
| Burst of `404` / `403` on sensitive paths | Recon / Enumeration | Medium | Rate-limit via WAF/reverse proxy; review exposed routes |
| Failed burst followed by `Accepted` session | Potential Compromise | High | Isolate host, revoke active sessions, escalate to Tier 2 |

---

## 🛡️ Containment & Hardening Notes

- **Host Controls:** Enforce SSH key-based authentication, disable password/root logins where feasible, and apply host firewall rules (`ufw` / `nftables`) or `fail2ban` thresholds.
- **Centralized Telemetry:** Forward logs to a SIEM (e.g., Wazuh, Elastic, Splunk) with retention and UTC normalization so cross-host timelines stay accurate.
- **False-Positive Hygiene:** Allowlist known vulnerability scanners, NAT gateways, and monitoring probes before tuning alert severity.

---

## 📁 Suggested Repository Layout

```text
linux-log-triage-soc-lab/
├── README.md
├── samples/
│   ├── sample_auth.log
│   └── sample_access.log
└── notes/
    └── escalation-template.md
```

---

## 👤 Author

**Yerik Xavier Chaparro Guaraca**  
*Cybersecurity Student — Collège Herzing (Montreal, QC)*  
*Focus: SOC Tier 1 Triage, OT/ICS Security, Linux/Windows Hardening & Digital Forensics*
