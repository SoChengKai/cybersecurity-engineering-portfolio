# Cybersecurity & Security Engineering Portfolio — So Cheng Kai

Welcome! This repository documents the **defensive security architectures, SIEM/SOAR pipelines, and security-hardened enterprise systems** I have designed, built, and verified in production and academic environments.

> **OPSEC & Employer Confidentiality Notice**  
> To respect employer confidentiality and operational security, **no proprietary source code, internal IP addresses, firewall serial numbers, credentials, employee records, or live logs are published here.** All network diagrams and payload schemas use RFC 5737 documentation IP addresses (`192.0.2.0/24`, `198.51.100.0/24`, `203.0.113.0/24`) and generic service placeholders.

---

## Portfolio Architecture Overview

```mermaid
flowchart LR
    FW["FortiGate Firewall\n(FortiOS v7.4)"] -->|RFC5424 TCP/514 Syslog| ALLOY["Grafana Alloy\n(Host Firewall Restricted)"]
    APP["Enterprise Web Suite\n(Flask / MySQL + /siem/v1/auth-events)"] -->|HTTPS + SHA-256 Token\nSQLite Checkpoint Collector| LOKI["Grafana Loki\n(Loopback-Only Log Store)"]
    ALLOY -->|Batched JSON Streams| LOKI
    LOKI --> GRAFANA["Grafana SOC Dashboard\n(21 Panels · 5s Refresh)"]
    GRAFANA -->|Alert Webhook\nSSL VPN Failures| SHUFFLE["Shuffle SOAR\n(Docker + OpenSearch)"]
    SHUFFLE -->|5m Fail vs 24h Success\nLoki HTTP API Query| LOKI
    SHUFFLE -->|Per-IP Approval Gate\nOne-Use Nonce| HUMAN["Analyst Review\n(Human-in-the-Loop)"]
    HUMAN -.->|Guarded Prototype\n58 Unit Tests| FW
```

---

## Case Studies

| # | Case Study | Core Domains | Key Outcomes |
|---|---|---|---|
| **01** | [FortiGate SIEM Pipeline & 21-Panel Grafana SOC Dashboard](./projects/01-fortigate-siem-grafana-loki/README.md) | SIEM Ingestion, Syslog, Firewall Monitoring, Operational SOPs | Migrated from 60s API polling to live RFC5424 TCP/514 Syslog; 21-panel 5s-refresh SOC dashboard; documented cutover, rollback, and DHCP-drift mitigation. |
| **02** | [Shuffle SOAR SSL VPN Triage & Guarded IP Containment](./projects/02-shuffle-soar-vpn-triage/README.md) | SOAR, Log Correlation, Threat Triage, Change-Control Safety | Automated 5-min failure vs. 24-hr `tunnel-up` compromise detection; prototyped human-in-the-loop Local-in deny driver verified by 58 unit tests and negative-test denials. |
| **03** | [Defense-in-Depth Enterprise Web Suite & Custom SIEM Collector](./projects/03-enterprise-appsec-siem-suite/README.md) | AppSec, Cryptography, RBAC, SIEM Integration, CI/CD | Shipped 3 production Flask/MySQL platforms (100 Python modules, 10,000+ lines of tests) using Claude Code with Fernet PII encryption, brute-force lockouts, and centralized auth telemetry. |
| **04** | [AI Automation Security & Academic Cybersecurity Projects](./projects/04-ai-automation-and-academic-security/README.md) | Workflow Security, API Threat Analysis, IoT & Blockchain Security | Maintained production n8n/REST API workflows with threat modeling; built AES-256 IoT security and blockchain/ML data-quality prototypes. |

---

## Engineering Principles Demonstrated Across Projects

1. **Visibility before enforcement:** Build clean, isolated, low-latency telemetry (`job=fortinet_syslog`, `job=app_audit`, synthetic test jobs strictly separated) before wiring automation.
2. **Fail-safe automation:** Query failures report `UNKNOWN` instead of `0`; destructive firewall actions require explicit signed-in human approval, one-use nonces, readback verification, and automatic test-object cleanup.
3. **Defense-in-depth by default:** Hash passwords (`scrypt`) and session tokens, enforce authorization on every server route (never UI-only), encrypt sensitive PII at rest with isolated keys (`0o600`), and verify file magic bytes.
4. **Verification & documentation:** Pair every pipeline or control with automated tests (unit + negative tests) and clear operator SOPs including rollback steps.

---

## Contact

- **Name:** So Cheng Kai
- **Target Roles:** SOC Analyst (L1/L2), Junior Cybersecurity Engineer, Detection / Security Operations Engineer (Singapore)
- **LinkedIn:** [https://www.linkedin.com/in/so-cheng-kai-389171302](https://www.linkedin.com/in/so-cheng-kai-389171302)
- **Email:** sovincents69@gmail.com
- **Google Cybersecurity Certificate:** [Verify on Coursera](https://coursera.org/verify/professional-cert/F031SGMHRZAU)
