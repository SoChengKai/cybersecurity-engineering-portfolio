# Case Study 02: Shuffle SOAR Automated SSL VPN Triage & Guarded IP Containment

> **Role:** MIS Executive | **Stack:** Shuffle SOAR (Docker, OpenSearch), Python 3.12, Grafana Alerting, Loki HTTP API, Fortinet FortiOS v7.4 REST API, `unittest`  
> **Sanitization Notice:** No proprietary scripts, API keys, internal IPs, or live firewall rules are included. Documentation IP `198.51.100.10/32` follows RFC 5737.

---

## 1. Problem Statement

Firewall monitoring surfaced recurring bursts of **FortiGate SSL VPN failed login attempts** (`type=event`, `subtype=vpn`, `action=ssl-login-fail`) from dozens of distinct remote IPs within minutes. Manual triage had two major risks:
1. **Compromise Blind Spot:** Checking manually whether any brute-forcing IP *also* achieved a successful SSL VPN login over the preceding 24 hours was slow and error-prone.
2. **Reckless Auto-Blocking Risk:** Blindly auto-blocking source IPs on a production firewall can lock out legitimate remote users, break shared NAT egress, or leave stale firewall policies behind.

---

## 2. SOAR Architecture & Workflow

```mermaid
sequenceDiagram
    participant G as Grafana Alerting
    participant S as Shuffle SOAR (Docker)
    participant L as Grafana Loki (127.0.0.1:3100)
    participant A as SOC Analyst (Approval Inbox)
    participant E as Local Guarded Executor (127.0.0.1)
    participant F as FortiGate REST API

    G->>S: Webhook (status=firing, alertname=SSL VPN Login Failures)
    Note over S: Skip investigation when status=resolved
    S->>L: Read-only LogQL query (5m ssl-login-fail by remip)
    L-->>S: Failed login counts + distinct remote IPs
    S->>L: Read-only LogQL query (24h action=tunnel-up, ssl.*)
    L-->>S: Matching successful VPN records (if any)
    Note over S: Prioritize overlap as HIGH PRIORITY / SUCCESS FOUND
    S->>A: Send structured triage report + per-IP approval request
    A-->>E: Signed-in approval + one-use nonce (Prototype Gate)
    E->>F: Preflight + Least-Privilege Local-in Policy Validation
```

---

## 3. Part A: Automated SSL VPN Compromise Correlation (Live-Validated)

### Design Highlights
- **Webhook Branching:** Deployed Dockerized **Shuffle SOAR** (`shuffle-frontend`, `shuffle-backend`, `shuffle-orborus`, `shuffle-opensearch`) receiving Grafana alert webhooks. Configured strict AND branch conditions (`status == firing` AND `alertname == Fortinet - SSL VPN Login Failures`) so `resolved` notifications automatically skip investigation.
- **Two-Window Correlation (`5m` vs. `24h`):**
  - Queries loopback Loki HTTP API for all `ssl-login-fail` records in the preceding 5 minutes, aggregating counts by `remip`.
  - Cross-checks every valid remote IP against all successful SSL VPN events (`action=tunnel-up`, `tunneltype` matching `ssl.*`, explicitly excluding `ssl-new-con`) over the preceding **24 hours**.
  - Surfaces any overlapping IP at the top of the report marked **`HIGH PRIORITY / SUCCESS FOUND`** with timestamp, remote IP, username, VPN type, and tunnel ID.
- **Fail-Safe Error Handling:**
  - Query timeout or failure reports counts as **`UNKNOWN`**, never misleadingly as `0`.
  - Empty syslog windows trigger a `NO_RECENT_SYSLOG` ingestion-health warning.
  - Missing/unparseable `remip` values generate an unattributed-IP warning without discarding total counts.
- **Verification:** Validated live against real Loki telemetry (e.g., correlating 25–27 failed logins across 19–21 distinct source IPs in seconds) plus **7 automated unit tests** covering positive overlap highlighting, no-match, query failure, detail-query failure, and missing `remip` fixtures.

---

## 4. Part B: Guarded Human-in-the-Loop IP Containment Prototype

Rather than enabling blind auto-blocking, I designed a strictly controlled containment prototype with defense-in-depth operational guardrails:

| Guardrail | Engineering Implementation |
|---|---|
| **Correct FortiOS Enforcement Mechanism** | Discovered via FortiOS v7.4 testing that standard banned-IP quarantine does not reliably block SSL VPN login connections; switched driver design to an IPv4 **Local-in deny policy** bound to a single `/32` source IP, the SSL VPN listening port, and a native **3600-second one-time schedule** so enforcement expires natively even if the host goes offline. |
| **Human Approval & One-Use Nonces** | Every containment action requires a signed-in positive decision in the Shuffle approval inbox tied to a single-use host manifest (`parent workflow`, `producer node`, `nonce`, `target IP`). Replaying a nonce or sending unapproved/direct IP requests returns **`403 / DENIED`** (verified via automated negative workflow test). |
| **Least-Privilege API Profile** | Scoped the FortiGate API administrator profile strictly to Firewall Read/Write + VPN Read with trusted-host `/32` restriction; the local bridge allowlists only four endpoints (`firewall/address`, `firewall.service/custom`, `firewall.schedule/onetime`, `firewall/local-in-policy`) and refuses arbitrary API calls. |
| **Secret Redaction & Safe Failure Cleanup** | Credentials are stored encrypted locally; error logging captures numeric vendor error codes while redacting API tokens and headers. Every controlled validation test verifies readback and deletes its own owned test objects cleanly (`Zero custom Local-in rules remain`). |
| **Change-Control Discipline** | Kept production enforcement intentionally **disabled** (`production enforcement = false`) when controlled live validation encountered FortiOS error `-651` (consistent with an interface belonging to an SD-WAN/zone) and minute-precision schedule rounding—fixed minute-alignment in code, added regression tests (**58 passing local tests**), and documented read-only CLI verification steps (`show system sdwan` / `show system zone`) without expanding admin permissions. |

---

## 5. Companion Standalone Log-Detection Prototype
Also built a zero-dependency Python 3.12 + SQLite FortiGate log analyzer prototype supporting key=value log import, live tailing (`watch`), and UDP syslog ingestion with three configurable detection rules:
- **Deny Spike:** ≥ 20 `deny/drop/blocked` events per source IP/VDOM within 300s
- **Multi-Port Scan Signal:** ≥ 15 distinct destination ports from one source within 300s
- **High/Critical IPS Alerts:** `subtype=ips` with `severity=high|critical`
- Includes alert deduplication, CIDR allowlisting (suppresses alert without dropping raw evidence), evidence retention (up to 100 event IDs per incident), and human review state tracking.

---

## 6. Skills Demonstrated
- **SOAR Engineering:** Shuffle SOAR deployment & workflow orchestration, Grafana webhook routing, Liquid template escaping, Python automation.
- **SOC Triage & Detection Logic:** Cross-window compromise correlation, fail-safe error semantics, anomaly thresholds.
- **Security Change Control:** Least-privilege REST API integration, one-use nonces, negative security testing (58 unit tests), secret redaction, disciplined rollback & cleanup.
