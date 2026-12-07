# Case Study 01: Real-Time FortiGate SIEM Pipeline & 21-Panel Grafana SOC Dashboard

> **Role:** MIS Executive | **Stack:** Fortinet FortiGate (FortiOS v7.4), Grafana Alloy, Grafana Loki, Grafana, Windows Defender Firewall, PowerShell, Python  
> **Sanitization Notice:** No proprietary scripts, internal IPs, firewall serials, or live logs are included. Example addresses use RFC 5737 documentation ranges (`192.0.2.x`, `198.51.100.x`).

---

## 1. Problem Statement

Firewall visibility initially relied on manual FortiGate console inspection and a 60-second read-only API polling collector. That created three operational gaps:
- **Latency & Blind Spots:** Short-lived traffic anomalies and SSL VPN brute-force bursts were delayed or harder to correlate across time windows.
- **API Token Overhead:** Polling required maintaining a read-only API token and handling collector backoff/retry complexity.
- **No Operator Runbook:** There was no standardized Security Operations dashboard or documented rollback procedure for day-to-day triage.

---

## 2. Target Architecture

```mermaid
flowchart LR
    FG["FortiGate Firewall\n(FortiOS v7.4.x)\nSource: 192.0.2.1"] -->|"RFC5424 TCP/514\nOctet-Counted Framing"| WFW["Host Firewall Allow Rule\n(Domain Profile Only:\nSource IP + TCP/514 + Alloy Binary)"]
    WFW --> ALLOY["Grafana Alloy\n(SHA-256 Verified Binary)\nStream Parsing & Labeling"]
    ALLOY -->|"HTTP Push\n127.0.0.1:3100\n(~1s Batching)"| LOKI["Grafana Loki\n(Loopback-Only Storage)"]
    LOKI -->|"LogQL Queries\njob=fortinet_syslog"| GRAF["Grafana SOC Dashboard\n(21 Panels · 5s Live Refresh)"]
    SYN["Synthetic Validation Events\n(job=fortinet_syslog_test)"] -.->|"Strictly Isolated\nCannot Trigger Cutover"| LOKI
```

---

## 3. Key Security & Engineering Decisions

### Controlled Migration from API Polling to Direct Syslog
- **Dual-path cutover (`migrate` -> `syslog`):** Ran Grafana Alloy alongside the existing 60-second API collector first, confirming real firewall records matching the expected sender IP, RFC5424 hostname, parsed log type, and `eventtime` arrived in Loki within a 5-minute window before automatically stopping the API collector.
- **Historical continuity:** Preserved older API-ingested logs under `job=fortinet_api` while isolating live direct Syslog streams under `job=fortinet_syslog` and synthetic tests under `job=fortinet_syslog_test`.

### Host & Transport Hardening
- **Least-privilege Windows Firewall rule:** Scoped the inbound TCP/514 allow rule strictly to the Domain network profile, the exact FortiGate source IP, the collector LAN destination IP, port 514, and the exact verified Grafana Alloy executable path.
- **Loopback-only control surfaces:** Bound both Grafana Loki (`127.0.0.1:3100`) and Grafana Alloy's HTTP health/control plane to loopback only—no WAN exposure or router port forwarding required.
- **Supply-chain binary verification:** Verified the downloaded Grafana Alloy release archive against official upstream `SHA256SUMS` before deployment.

### 21-Panel Security Operations Dashboard & Operator SOP
- Designed a **21-panel English Security Operations dashboard** refreshing every 5 seconds covering forward traffic volume, blocked/denied traffic spikes, top talkers/destinations, port/service breakdowns, and SSL VPN authentication events.
- Validated TCP octet-counted framing, JSON field packing, exact nanosecond timestamp parsing, synthetic test isolation, and all 20+ dashboard LogQL queries before live cutover.
- Authored a step-by-step **Operator SOP** covering live monitoring, health checks, incident diagnostics, and deterministic rollback to API ingestion without deleting historical Loki data.

---

## 4. Real Operational Incident & Lessons Learned

- **DHCP Receiver Drift Detection:** After initial cutover, live syslog ingestion stopped when Windows DHCP reassigned the collector workstation's LAN IP. Troubleshooting immediately isolated the mismatch between the Alloy bind address, Windows Firewall rule, and FortiGate syslog target—leading to a formal operational fix: **MAC-bound DHCP reservation** plus synchronized update procedures across all three config points.
- **Honest Durability Boundaries:** Documented clearly in operations notes that Alloy's default batching is in-memory (not a durable disk spool) and LAN TCP syslog lacked TLS on the initial hop, establishing a transparent roadmap for TLS syslog and dedicated static-IP server hosting.

---

## 5. Skills Demonstrated
- **SIEM & Log Engineering:** RFC5424 Syslog parsing, Grafana Alloy pipelines, Grafana Loki labeling & LogQL query validation, zero-data-loss cutover & rollback planning.
- **Network & Host Security:** Fortinet FortiOS v7.4 telemetry, least-privilege host firewall scoping, loopback-only service architecture, SHA-256 supply-chain verification.
- **SOC Operations:** Dashboard design (21 live panels), SOP authoring, root-cause incident troubleshooting.
