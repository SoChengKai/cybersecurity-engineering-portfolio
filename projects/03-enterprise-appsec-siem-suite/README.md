# Case Study 03: Defense-in-Depth Enterprise Web Suite & Custom SIEM Audit Telemetry

> **Role:** MIS Executive | **Stack:** Python 3.12, Flask, MySQL / MariaDB, SQLite, JavaScript, GitHub Actions CI, Cloudflare Tunnel, Passenger WSGI, Cryptography (`Fernet`), Grafana Loki, **Claude Code**  
> **Sanitization Notice:** All three production systems live in private repositories. This case study documents the **security architecture, cryptography design, SIEM telemetry contract, and testing discipline** without exposing source code, internal domains, or employer data.

---

## 1. Executive Summary

To replace fragmented manual Excel and chat-based workflows across cold-storage warehouses, two factory sites, and five retail outlets, I architected, tested, and deployed **three production internal web applications** using **Claude Code** and GitHub Actions CI:

| System | Scale | Core Capabilities | Automated Test Coverage |
|---|---|---|---|
| **Enterprise Portal & Multi-Team Ticketing** *(Company Portal)* | 50 Python modules · 2 factory sites | Multi-team ticketing (IT, Maintenance, Safety & Quality), QR asset tracking, project workspaces, approvals, visitor QR logs, HR annual declarations, read-only cross-DB inventory dashboards | 5,183-line automated test suite |
| **Multi-Warehouse & Kiosk Inventory Platform** *(InventoryApp)* | 27 Python modules · Multiple cold-storage & kiosk sites | Rack/pallet inventory, expiry alarms, inter-store transfers, finance valuation, barcode scanning, **custom `/siem/v1/auth-events` SIEM audit feed** | 3,758-line automated test suite |
| **Multi-Outlet Retail Operations App** *(Retail Inventory)* | 23 Python modules · 5 supermarket outlets (668+ SKUs, 43 suppliers) | Store vs. On-Rack stock tracking, camera/scanner barcode & PLU parsing, multilingual UI (English, Chinese, Malay, Burmese), idempotent ERP purchase-order integration (`commandId`), automated daily backups | 1,447-line automated test suite |

---

## 2. Application Security Controls Matrix (Defense-in-Depth)

Every application was built with **security enforced on the server**, never relying on hidden UI tabs or perimeter trust alone:

| Security Domain | Controls Implemented |
|---|---|
| **Authentication & Session Security** | Passwords hashed with **`scrypt`**; active session tokens stored **hashed** in the database so a stolen DB dump cannot hijack sessions. Automatic session invalidation on password change, role/store scope change, or account deactivation. |
| **Brute-Force Protection & Alerting** | Multi-threshold rate limiting and lockout across 10-minute sliding windows: **5 failures** per work-ID + IP, **20 failures** per IP, or **30 failures** per work-ID globally -> **10-minute lockout + security alarm** logged for administrators. |
| **Granular Server-Side RBAC & Separation of Duties** | Multi-role & capability-based access control checked on every backend endpoint. Store/outlet accounts are strictly scoped (requests for unassigned stores are refused server-side). Sensitive HR annual declarations (employee/spouse/beneficiary PII) are restricted **person-by-person only** and explicitly **inaccessible even to IT admins**. |
| **Automated Offboarding Deprovisioning** | Importing HR's active staff roster automatically deactivates accounts for departing employees, preventing orphaned access while preserving historical audit attribution (accounts are disabled, never hard-deleted). |
| **Field-Level Authenticated PII Encryption** | Employee IC numbers, passport numbers, and tax IDs in HR declarations are encrypted at rest using Python `cryptography`'s **`Fernet` (AES-128-CBC + HMAC-SHA256)**. The key resides in an external **`0o600`** file outside git, database dumps, and backups; the database stores only a **16-hex SHA-256 key fingerprint** in `meta` to detect missing or mismatched keys instead of silently overwriting ciphertext. |
| **Web, Upload & Proxy Hardening** | Strict **Content Security Policy (CSP)** restricting scripts to self-origin; **CSRF/SameSite** protections; **file magic-byte content validation** verifying uploaded documents/images match their declared file types; HTTPS-only cookie flags, `Host` header allowlisting, `X-Forwarded-For` / `X-Forwarded-Proto` reverse-proxy & Cloudflare Tunnel support, and IP-restricted admin database tools. |
| **Audit Trails & Idempotency** | Immutable audit logging of logins, failed logins, access grants/removals (`ACCESS_GRANTED`, `ACCESS_REMOVED`), account changes, stock changes, and admin queries. External ERP purchase-order integration uses deterministic **`commandId`** keys so duplicate approvals cannot generate duplicate orders. |

---

## 3. Custom Application SIEM Integration (`InventoryApp` -> Grafana Loki)

To unify application authentication visibility alongside FortiGate firewall logs in Grafana Loki, I engineered a pull-based, read-only SIEM telemetry pipeline:

```mermaid
flowchart LR
    APP["InventoryApp\nGET /siem/v1/auth-events\n(Read-Only Blueprint)"] -->|"HTTPS Enforced\nX-Inventory-SIEM-Token\n(SHA-256 + hmac.compare_digest)"| COL["Python SIEM Collector\n(inventory_siem_api_to_loki.py)"]
    COL <-->|"Atomic BEGIN IMMEDIATE\nCursor Checkpoint (after_id)"| STATE["Local SQLite State\n(Source-Bound Checkpoints)"]
    COL -->|"POST /loki/api/v1/push\njob=app_audit\n(127.0.0.1:3100)"| LOKI["Grafana Loki\n(Unified Firewall + App Logs)"]
```

### Security & Reliability Properties of the SIEM Collector
- **Constant-Time Token Authentication:** Server stores only the SHA-256 hex digest (`INVENTORY_SIEM_TOKEN_SHA256`) and verifies incoming headers with `hmac.compare_digest` to prevent timing side channels. Endpoint stays disabled (`404`) when no digest is configured and refuses non-HTTPS requests (`403`) in public mode.
- **Strict Response & Cursor Validation:** Enforces response size caps (`<= 1 MiB`), strict monotonic `audit_id` ordering, schema validation (`LOGIN` -> `success`, `LOGIN_FAILED` -> `failure`, UTC ISO-8601 timestamps, validated IP via Python `ipaddress`), and atomic SQLite checkpointing so a failed Loki push **never advances the cursor** (preventing silent log loss).
- **Sanitized Event Schema Example:**
```json
{
  "audit_id": 1042,
  "timestamp": "2026-12-01T08:15:22+00:00",
  "event_type": "login",
  "action": "LOGIN_FAILED",
  "outcome": "failure",
  "actor": "emp_10042",
  "source_ip": "198.51.100.24"
}
```

---

## 4. Engineering Workflow & Quality Discipline
- Used **Claude Code** as an engineering co-pilot alongside **Ruff linting** and **GitHub Actions CI** to maintain clean modular architecture across 100 Python modules.
- Validated authentication, authorization boundaries, encryption key-mismatch failure states, brute-force lockouts, and SIEM cursor edge cases across **10,388+ combined lines of automated tests** running against isolated ephemeral databases.

---

## 5. Skills Demonstrated
- **Application Security (OWASP):** Authentication, session security, RBAC, separation of duties, CSRF/CSP, secure file upload verification, brute-force defense.
- **Applied Cryptography:** `scrypt`, `Fernet` (AES-128 + HMAC-SHA256), SHA-256 constant-time verification (`hmac.compare_digest`), external key isolation & fingerprint checks.
- **SIEM Integration & Secure SDLC:** Structured JSON audit APIs, resilient log collectors, CI/CD automated security testing, Cloudflare Tunnel reverse-proxy hardening.
