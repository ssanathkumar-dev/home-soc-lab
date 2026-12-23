# 🛡️ Home SOC & Detection Engineering Lab

A self-hosted Security Operations Center (SOC) lab built on **Ubuntu Server** (`192.168.147.130`) that combines intrusion detection, deception, network flow visibility, centralized log shipping, and encrypted remote access into a dark-mode, purple-accented **Splunk Enterprise** monitoring dashboard.

---

## 🏗️ Lab Architecture

| Component | Role | Access / Endpoint |
| :--- | :--- | :--- |
| **Splunk Enterprise (Docker)** | SIEM, Log Indexing, Dashboards & HEC | `http://<HOST_IP>:8000` |
| **Suricata IDS** | Network Intrusion Detection (`eve.json`) | Systemd Service (`suricata`) |
| **OpenCanary** | Honeypot / Deception Sensor | `/var/log/opencanary.log` |
| **ntopng** | Real-time Network Traffic & Flow Visibility | `http://<HOST_IP>:3000` |
| **Fluentd (`fluent-package`)** | Log Aggregation & Shipping to Splunk HEC | Systemd Service (`fluentd`) |
| **Tailscale** | Zero-Config Encrypted Remote Access (VPN) | `tailscale ip -4` (`100.x.x.x`) |

---

## 📊 Splunk Dashboard: Home SOC Lab Overview

Built in **Splunk Dashboard Studio** with a custom dark-mode purple theme:

* **KPI Cards:**
  * **Total Filtered Alerts** — Non-stream Suricata alerts excluding local dashboard noise (`dest_port!=8000`)
  * **Unique Attacker IPs** — Distinct source IPs (`dc(src_ip)`) triggering IDS alerts
  * **OpenCanary Hits** — Total honeypot interaction events
* **Visualizations:**
  * **Top Triggered Signatures** — Horizontal bar chart ranking the top 10 Suricata alert signatures
  * **Suricata Alert Table** & **OpenCanary Log Feed** — Raw event drill-down

### Key SPL Queries

**Total Filtered Alerts**
```spl
source="/var/log/suricata/eve.json" event_type="alert" dest_port!=8000 NOT "SURICATA STREAM"
| stats count