# Project Document: BunkerWeb (Native Linux WAF) in Front of Apache HTTP Server

---
<img width="840" height="472" alt="image" src="https://github.com/user-attachments/assets/2af013bd-da52-43e8-9893-0916e5889a75" />

---


- **Document Version:** 1.0
- **Architecture Pattern:** Dedicated WAF Host (Linux, **no Docker**) -> Dedicated Backend Host (Linux + Apache + Web App)
- **Scope:** Architecture review, native Linux deployment, Apache backend hardening, WAF tuning, authorized attack testing, and operational runbooks.

---

## 1. Executive Summary & Project Assessment

BunkerWeb is a strong fit as an **HTTP/HTTPS reverse proxy and WAF** positioned in front of an existing Apache server without rewriting application code.

### Key Alignment with Your Requirements
- **No Docker on the WAF server:** BunkerWeb supports native Linux installations (via OS repositories/installer and `systemd` services such as `bunkerweb` and `bunkerweb-ui`, with optional API/cluster components). Verify exact package/repository availability for your target Linux distribution and release before freezing automation.
- **Two-server separation:** Isolates ingress filtering (`SRV-WAF`) from application execution (`SRV-WEB`), eliminating direct public exposure of Apache.
- **Realistic security validation:** Enables repeatable testing of SQLi, XSS, path traversal, scanner signatures, rate limiting, and false-positive tuning.

### Primary Risks to Manage
1. **WAF bypass:** If Apache remains reachable on ports `80`/`443` from external/untrusted networks, attackers can skip BunkerWeb.
2. **False positives:** OWASP CRS rules can block legitimate search queries, rich HTML editors, or complex JSON APIs.
3. **Aggressive defaults:** Low rate limits (e.g., `2r/s`) and automatic IP bans can lock out NATed offices, CDNs, or test runners.
4. **Client IP spoofing:** Apache must trust `X-Forwarded-For` / `RemoteIP` **only** from `SRV-WAF`.

---

## 2. Target Architecture & Network Design

### Topology

```text
[Authorized Tester / Clients]
            |
       HTTPS (443)
            v
+---------------------------------------+
| SRV-WAF (Linux, NO Docker)            |
| - BunkerWeb (NGINX + ModSecurity/CRS) |
| - BunkerWeb UI (restricted admin)     |
| - Local state/scheduler services      |
+---------------------------------------+
            |
   Private HTTP/HTTPS (e.g. 8080/8443)
   (Allowed ONLY from SRV-WAF IP)
            v
+---------------------------------------+
| SRV-WEB (Linux, Native)               |
| - Apache HTTP Server (mod_remoteip)   |
| - PHP-FPM / App runtime               |
| - Target Web Application              |
+---------------------------------------+
```

### Example Addressing (Replace with Lab/LAN Subnets)
| Node | Role | Example IP | Exposed Ports | Notes |
| :--- | :--- | :--- | :--- | :--- |
| `SRV-WAF` | Native BunkerWeb WAF + UI | `192.168.10.10` | `80/tcp`, `443/tcp`, `443/udp` (UI `7000` restricted) | No Docker daemon required |
| `SRV-WEB` | Native Apache + Web App | `192.168.20.10` | `8080/tcp` (or `8443/tcp`) from `192.168.10.10` only | Block public `80`/`443` |
| `SRV-ATK` | Authorized Test Runner | `192.168.10.50` | Outbound only | Lab/staging only |

---

## 3. Prerequisites & Readiness Checklist

- [ ] Written authorization and isolated lab/staging targets for attack testing.
- [ ] Two Linux VMs (e.g., Ubuntu/Debian LTS) with `sudo` access, synchronized NTP time (`timedatectl`), and DNS/hosts resolution.
- [ ] TLS certificates (Let's Encrypt if publicly reachable, or internal CA cert for lab/mTLS).
- [ ] Baseline backup/snapshot of `SRV-WEB` and the test application.
- [ ] Log retention plan for BunkerWeb/ModSecurity logs and Apache access/error logs.

---

## 4. Step-by-Step Deployment Guide

### Phase 1: Prepare `SRV-WEB` (Apache & Application)

1. **Install Apache and your application** natively on `SRV-WEB` (e.g., `apache2`, PHP-FPM if needed, app files under `/var/www/app`).
2. **Bind Apache to private backend port/IP** (do not expose public `80`/`443` externally):
   ```apache
   # /etc/apache2/ports.conf (or dedicated backend vhost)
   Listen 192.168.20.10:8080
   ```
3. **Configure `mod_remoteip` to preserve real client IPs** (trust only `SRV-WAF`):
   ```apache
   a2enmod remoteip
   ```
   ```apache
   # /etc/apache2/conf-available/remoteip.conf
   RemoteIPHeader X-Forwarded-For
   RemoteIPTrustedProxy 192.168.10.10
   ```
   ```apache
   a2enconf remoteip
   ```
4. **Configure the application VirtualHost** and forward-header awareness:
   ```apache
   <VirtualHost 192.168.20.10:8080>
       ServerName app.lab.local
       DocumentRoot /var/www/app/public

       <Directory /var/www/app/public>
           AllowOverride All
           Require all granted
       </Directory>

       ErrorLog ${APACHE_LOG_DIR}/app-waf-error.log
       CustomLog ${APACHE_LOG_DIR}/app-waf-access.log combined
   </VirtualHost>
   ```
5. **Enforce firewall rules on `SRV-WEB`** (example with `ufw`):
   ```bash
   sudo ufw default deny incoming
   sudo ufw default allow outgoing
   sudo ufw allow from 192.168.10.10 to any port 8080 proto tcp
   sudo ufw allow from <ADMIN_SUBNET> to any port 22 proto tcp
   sudo ufw enable
   ```
   - **Verification:** `curl -i http://192.168.20.10:8080/` succeeds from `SRV-WAF` and is blocked/timed out from an external host.

---

### Phase 2: Install BunkerWeb Natively on `SRV-WAF` (No Docker)

1. **Harden base OS & firewall on `SRV-WAF`:**
   ```bash
   sudo apt update && sudo apt -y upgrade
   sudo timedatectl set-timezone UTC
   sudo ufw default deny incoming
   sudo ufw default allow outgoing
   sudo ufw allow 80/tcp
   sudo ufw allow 443/tcp
   sudo ufw allow 443/udp
   sudo ufw allow from <ADMIN_SUBNET> to any port 22 proto tcp
   sudo ufw allow from <ADMIN_SUBNET> to any port 7000 proto tcp
   sudo ufw enable
   ```
2. **Install BunkerWeb natively** (follow BunkerWeb's official Linux native installation instructions for your exact OS version and pin versions where appropriate).
   - Confirm no Docker engine is required or running for the WAF data plane.
   - Check/enable `systemd` units (`bunkerweb`, `bunkerweb-ui`, and any optional API/scheduler services per your release).
3. **Lock down the API & Web UI:**
   - Keep internal/management APIs bound to loopback or private management interfaces—never public `0.0.0.0`.
   - Set strong admin credentials, restrict UI access by IP/VPN, and place it behind TLS.
   - **Verification:** `systemctl status bunkerweb bunkerweb-ui` reports active/healthy, and external port scans show only `80`/`443` open.

---

### Phase 3: Reverse Proxy, TLS & WAF Policy Configuration

1. **Define the service in BunkerWeb** (via UI or `/etc/bunkerweb/` configuration per your version):
   - `SERVER_NAME`: `app.lab.local`
   - `USE_REVERSE_PROXY`: `yes`
   - `REVERSE_PROXY_URL`: `/`
   - `REVERSE_PROXY_HOST`: `http://192.168.20.10:8080` (or HTTPS backend if crossing untrusted zones)
2. **Enable TLS & header forwarding:**
   - Terminate HTTPS at BunkerWeb; ensure `X-Forwarded-For`, `X-Real-IP`, and `X-Forwarded-Proto` are forwarded cleanly so Apache/app avoid redirect loops.
3. **Stage OWASP CRS & protections safely:**
   - Start at **Paranoia Level 1 (PL1)** during baseline testing.
   - Tune rate limits per route (login/auth stricter than static assets/API endpoints).
   - Keep auto-ban thresholds conservative initially; whitelist known lab/admin/NAT ranges during verification.
   - **Verification:** `curl -k https://app.lab.local/` returns HTTP `200` (or expected app code) and Apache's `app-waf-access.log` records the **real client IP**, not `192.168.10.10`.

---

### Phase 4: Controlled Attack Testing & Tuning

Run tests **only** from `SRV-ATK` against your authorized lab/staging environment.

1. **Baseline functional & false-positive test:**
   - Exercise login, search forms, file uploads, pagination, and API calls.
   - Record any `403`/`429` responses and inspect ModSecurity/BunkerWeb logs.
2. **Signature & exploit-class validation (safe payloads):**
   - **SQLi probes:** e.g., `' OR '1'='1`, `UNION SELECT` in query/form parameters.
   - **XSS probes:** e.g., `<script>alert(1)</script>`, event-handler payloads.
   - **Path traversal / LFI:** e.g., `../../etc/passwd`, encoded variants.
   - **Scanner/protocol checks:** automated scanner headers/user-agents and malformed HTTP methods.
3. **Rate-limit & resilience checks:**
   - Burst requests against `/login` vs. static routes; verify `429` behavior without accidentally banning the entire test subnet permanently.
4. **Bypass verification:**
   - Attempt direct access to `SRV-WEB:8080` and spoofed `X-Forwarded-For: 127.0.0.1` headers through `SRV-WAF`.
5. **Rule exclusion workflow (avoid disabling WAF globally):**
   - Identify the exact CRS rule ID causing a false positive.
   - Scope the exception to the specific path/parameter, re-test legitimate traffic, and re-verify attack blocking.
   - **Verification:** Attack probes return `403` (or expected block action), bypass attempts fail, and Apache logs show real attacker IPs.

---

### Phase 5: Cutover, Monitoring & Rollback

1. **Cutover:** Update DNS/hosts to point `app.lab.local` to `SRV-WAF` (`192.168.10.10`).
2. **Monitor KPIs:** `403` spikes, `429` rates, `502/504` upstream errors, CPU/RAM, TLS expiry, IP bans, and ModSecurity audit logs.
3. **Rollback plan:**
   - If a critical outage occurs during testing, revert `SRV-WAF` rule changes first; only if the WAF itself is unhealthy, restore service per your approved change window and re-close direct Apache exposure immediately afterward.

---

## 5. Deliverables & Artifacts Template

- `docs/architecture-diagram.md` — Network zones, IPs, firewall matrix.
- `configs/apache/remoteip.conf` & `vhost-backend.conf` — Backend binding and trusted proxy config.
- `configs/bunkerweb/` — Service definitions, CRS paranoia level, rate-limit profiles, scoped exclusions.
- `tests/attack-matrix.csv` — Test ID, vector, payload/command, expected status, actual status, rule ID, evidence log.
- `runbooks/unban-and-incident.md` — IP unban procedure, false-positive exception approval, log triage.
