# Project Document: BunkerWeb (Native Linux WAF) in Front of Apache HTTP Server

---
<img width="840" height="472" alt="image" src="https://github.com/user-attachments/assets/2af013bd-da52-43e8-9893-0916e5889a75" />

---


## 1.INTRODUCTION  :

## 2.INSTALLATION : 

### a) Installation of Bunkerweb : 

To install **BunkerWeb natively on a Linux machine (without Docker)**, the official approach relies on BunkerWeb's APT/RPM repositories and `systemd` services (`bunkerweb`, `bunkerweb-scheduler`, and optionally the web UI). Because exact repository commands and package names vary across distributions and release branches (for example, `1.6.x`), verify the **Linux integration** page on `docs.bunkerweb.io` before running the install.

#### i) Prepare the Linux host (`SRV-WAF`) :
```bash
sudo apt update && sudo apt -y upgrade
sudo apt install -y curl gnupg2 ca-certificates lsb-release
sudo timedatectl set-timezone UTC
```
Allow only the required traffic (`80/tcp`, `443/tcp`, `443/udp`, SSH, and restricted admin access) using `ufw` or `nftables`.

<img width="1470" height="446" alt="image" src="https://github.com/user-attachments/assets/f08275e5-7da0-45fc-ab86-c0e6afa7d4fc" />


#### ii) Add the repository and install native packages :
- Add the GPG key and official BunkerWeb repository for your distribution (Debian/Ubuntu/RHEL) following the official documentation for your release.
- Install the core package (and scheduler/UI components if split in your version):
   ```bash
   sudo apt update
   sudo apt install -y bunkerweb
   ```
   *(Depending on the release, you can also enable/install the UI component or manage settings declaratively via config files.)*

#### iii) Configure the reverse proxy to Apache (`SRV-WEB`) :
Edit `/etc/bunkerweb/variables.env` (or the service environment file used by your version) to point to your private Apache backend:
```ini
SERVER_NAME=app.example.com
USE_REVERSE_PROXY=yes
REVERSE_PROXY_URL=/
REVERSE_PROXY_HOST=http://192.168.20.10:8080

# Preserve real client IP if a CDN or load balancer sits in front of BunkerWeb
USE_REAL_IP=yes
REAL_IP_HEADER=X-Forwarded-For
```

#### iiii) Start and verify `systemd` services :
```bash
sudo systemctl enable --now bunkerweb
sudo systemctl status bunkerweb bunkerweb-scheduler
```
After configuration changes:
```bash
sudo systemctl reload bunkerweb
```

#### iiiii) Quick verification checks :
- **Config files**: `/etc/bunkerweb/variables.env` (and UI config if enabled).
- **API / UI**: Keep internal management APIs bound to `127.0.0.1` or a filtered admin network—never exposed directly to the internet.
- **Apache side (`SRV-WEB`)**: Listen only on the private interface (`192.168.20.10:8080`) and enable `mod_remoteip` trusting only `SRV-WAF`.

If you share your exact distro (for example, Ubuntu 24.04 or Debian 12) and whether you want local or remote UI management, I can help tailor the config files.






- `tests/attack-matrix.csv` — Test ID, vector, payload/command, expected status, actual status, rule ID, evidence log.
- `runbooks/unban-and-incident.md` — IP unban procedure, false-positive exception approval, log triage.
