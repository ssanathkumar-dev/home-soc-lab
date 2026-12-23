# Home SOC & Detection Engineering Lab

A self-hosted Security Operations Center (SOC) and detection engineering lab running on an Ubuntu Server VM. It integrates **Splunk** (Docker), **Suricata IDS/IPS**, **OpenCanary** honeypots, **ntopng** network flow analytics, **Fluentd** log forwarding, and **Tailscale** private remote access.

---

## Architecture Overview

![Home SOC Lab Architecture Diagram](docs/screenshots/architecture-diagram.png)

| Component | Role | Status / Access |
| :--- | :--- | :--- |
| **Splunk** (Docker) | SIEM, log indexing, SPL queries, and Dashboard Studio | Port `8000` (Web UI), `8088` (HEC) |
| **Suricata** | Network IDS/IPS generating `eve.json` alerts | Systemd service (`suricata.service`) |
| **OpenCanary** | Low-interaction honeypot (SSH, HTTP, etc.) | Alerts ingested as `opencanary-1` |
| **ntopng** | High-speed network traffic & flow visibility | Port `3000` (`ntopng.service`) |
| **Fluentd** | Log collector & forwarder to Splunk HEC | Systemd service (`fluentd.service`) |
| **Tailscale** | Zero-config WireGuard mesh VPN for remote access | Private IP `100.101.41.113` |

---

## Screenshots

### Splunk Home SOC Lab Overview Dashboard
Dark-mode Splunk Dashboard Studio view displaying filtered Suricata alerts, OpenCanary honeypot hits, KPI cards (**783** Total Filtered Alerts, **80** Unique Attacker IPs, **23** OpenCanary Hits), and top alert signatures.

![Home SOC Lab Overview Dashboard](docs/screenshots/splunk-overview-dashboard.png)

### ntopng Network Traffic & Flow Visibility
Real-time top flow talkers and host communication visibility across the lab subnet.

![ntopng Top Flow Talkers](docs/screenshots/ntopng-dashboard.png)

### Fluentd to Splunk HEC Verification
Confirmation that Fluentd test events (`http:fluentd-hec`) and live Suricata `eve.json` events are indexed in Splunk.

![Fluentd HEC Indexed Events](docs/screenshots/fluentd-hec-verified.png)

### Tailscale Remote Access
Private Tailscale mesh connection to `ubuntu-server` (`100.101.41.113`) for secure remote SOC access.

![Tailscale Admin Console Connected](docs/screenshots/tailscale-connected.png)
![Tailscale Service Status](docs/screenshots/tailscale-status.png)

### Service Health Verification
Verified operational status of the Splunk Docker container and all core systemd services.

![Splunk Docker Status](docs/screenshots/splunk-docker-status.png)
![Suricata Status](docs/screenshots/suricata-status.png)
![ntopng Status](docs/screenshots/ntopng-status.png)
![Fluentd Status](docs/screenshots/fluentd-status.png)

---

## Quick Verification Commands

Check the Splunk container and core services on the Ubuntu Server VM:

```bash
sudo docker ps
sudo systemctl status suricata ntopng tailscaled fluentd --no-pager
```

---

## Privacy & Sanitization Notice

All screenshots in `docs/screenshots/` have been sanitized prior to publishing: personal email addresses and public STUN/endpoint IPs have been redacted, while internal lab subnet IPs (`192.168.147.x`) and private Tailscale CGNAT addresses (`100.101.41.113`) are retained for documentation clarity.

---

## Author

**S. Sanath Kumar**  
* GitHub: [@ssanathkumar-dev](https://github.com/ssanathkumar-dev)
* LinkedIn: [linkedin.com/in/s-sanath-kumar](https://linkedin.com/in/s-sanath-kumar)