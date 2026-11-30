<div align="center">
  <img src="assets/cover-hero.png" alt="ImagiTech Autoscript Pro — Multi-Protocol VPN & SSH Orchestration Engine" width="100%" />

  <br />

  <p>
    <a href="https://pro.imagitech.online"><img alt="Web Portal" src="https://img.shields.io/badge/Portal-pro.imagitech.online-ff4d36?style=for-the-badge" /></a>
    <a href="https://pro.imagitech.online/en/protocols/"><img alt="Platform" src="https://img.shields.io/badge/OS-Ubuntu%2020--24%20%7C%20Debian%2011--12-0ea5e9?style=for-the-badge" /></a>
    <a href="https://pro.imagitech.online/en/docs/"><img alt="Architecture" src="https://img.shields.io/badge/Arch-x86__64-10b981?style=for-the-badge" /></a>
    <a href="https://t.me/imagivpnbot"><img alt="Telegram Bot" src="https://img.shields.io/badge/Bot-%40imagivpnbot-2563eb?style=for-the-badge&logo=telegram&logoColor=white" /></a>
  </p>

  <p>
    <strong>One command turns a clean Linux VPS into a private multi-protocol VPN stack with automated Cloudflare Host/NS DNS, Xray REALITY, WS/WSS multiplexing, SlowDNS, UDP Custom, session enforcement, a terminal HUD, and a Telegram controller.</strong>
  </p>

  <p>
    <a href="#-portal-onboarding--one-command-deploy">Quickstart</a> ·
    <a href="#-multi-protocol-engine--port-map">Protocols</a> ·
    <a href="#-terminal-hud--headless-cli-api">Dashboard &amp; CLI</a> ·
    <a href="#-telegram-server-controller">Telegram Bot</a> ·
    <a href="#-security-architecture--recovery">Architecture &amp; Backups</a> ·
    <a href="https://pro.imagitech.online/en/quickstart/">Docs</a>
  </p>
</div>

---

ImagiTech Autoscript Pro provisions a sandboxed multi-protocol proxy environment under `/opt/imagitech/` with real-time concurrent login tracking, byte-level quota enforcement, AES-256-CBC encrypted backups, automatic `Host (A)` and `SlowDNS (NS)` provisioning, and remote administration over both SSH (`menu` / `imagitech`) and Telegram (`@imagivpnbot` / server controller).

### Verified Target Platforms (`x86_64` only)

| Distribution | Status | Notes |
| :--- | :--- | :--- |
| **Ubuntu 24.04 LTS** | Verified | Static `imagitech_core` binary, Python 3.12 services, `systemd-resolved` port 53 release |
| **Ubuntu 22.04 LTS** | Verified | Stops `dropbear.socket` cleanly so Dropbear never collides with OpenSSH port `22` |
| **Ubuntu 20.04 LTS** | Verified | Statically linked `imagitech_core` avoids `GLIBC_2.34` dependency mismatches |
| **Debian 12 (Bookworm)** | Verified | Automatic `journalctl` fallback for failed SSH audit logs when `/var/log/auth.log` is absent |
| **Debian 11 (Bullseye)** | Verified | Full ECDSA ACME provisioning and `netfilter-persistent` UDP routing |

> **Unsupported:** `ARM64` boards (Oracle Ampere, Raspberry Pi), `Debian 13 (Trixie)`, and `OpenVZ` containers lacking `iptables` NAT support.

---

<a id="-portal-onboarding--one-command-deploy"></a>
<p align="center">
  <img src="assets/header-onboarding.png" alt="01 — Portal Onboarding & One-Command Deploy" width="100%" />
</p>

### 1. Whitelist Your VPS IP & Claim Automatic DNS

Before running the installer, whitelist your server's public IPv4 address via the **[Web Client Portal](https://pro.imagitech.online/en/portal/)** (email + 6-digit OTP verification, IP swapping, Paystack NGN/USD & USDT support) or through **[@imagivpnbot](https://t.me/imagivpnbot)** on Telegram.

Once your IP is licensed, the backend automatically provisions:
- **`Host (A)` record:** `<prefix>.imagitech.online` → your VPS IPv4 (`120s` TTL)
- **`SlowDNS (NS)` delegation:** `ns-<prefix>.imagitech.online` → `<prefix>.imagitech.online` (`120s` TTL)

<div align="center">
  <img src="assets/desktop-portal.png" alt="ImagiTech Web Client Portal — Desktop Screenshot" width="100%" />
</div>

### 2. Open Firewall Ports (Cloud Providers)

If deploying on **Microsoft Azure**, **AWS EC2**, or **Oracle Cloud**, open these inbound security group rules before installation so Let's Encrypt issuance and all transports succeed:

| Protocol | Ports |
| :--- | :--- |
| **TCP** | `22`, `80`, `443`, `8080`, `8443`, `8880` |
| **UDP** | `53`, `36712` |

### 3. Deploy with One Command

SSH into your fresh VPS as `root` (`sudo su -`) and run:

```bash
apt update && apt upgrade -y
bash <(curl -sL https://vpn.imagitech.online/install.sh)
```

The installer verifies your server IP license against the control edge and executes **five modular deployment phases**:
1. `01-core-setup.sh` — Installs dependencies, configures TCP BBR (`fq` + `bbr`), initializes SQLite (`database.db`), and auto-loads `Host`/`NS` domain configuration.
2. `02-deploy-routing.sh` — Deploys HAProxy TLS/HTTP multiplexing, Nginx decoy server, Dropbear (`109`, `143`), async `ws-proxy.py` / `wss-injector.py`, and Let's Encrypt certificates.
3. `03-deploy-sidecars.sh` — Configures DNSTT SlowDNS (`UDP 53 -> 5300`), UDP Custom (`UDP 36712` with `iptables` DNAT), and Dante SOCKS5.
4. `04-deploy-xray.sh` — Installs latest `Xray-core`, generates X25519 REALITY keys (`reality.priv`, `reality.pub`, `reality.sid`), and wires gRPC Stats API (`127.0.0.1:10085`).
5. `05-deploy-monitor.sh` — Installs `speedtest` & `btop`, deploys `imagitech-monitor` daemon, links global `/usr/local/sbin/menu` & `/usr/local/bin/imagitech`, enables hourly license heartbeat + `imagitech-license-guard.path`, and reboots cleanly.

<div align="center">
  <img src="assets/desktop-web-hero.png" alt="pro.imagitech.online — Desktop Homepage & Install Overview" width="100%" />
</div>

> **Video Walkthroughs:**
> - [Part 1 · Create an Ubuntu 24.04 Cloud VM on Microsoft Azure & Open NSG Ports (2:44)](https://youtu.be/yjg_QeqZ6JY)
> - [Part 2 · One-Command Autoscript Pro Install & First Client Provisioning (3:15)](https://youtu.be/n7qCnfMJEC0)

---

<a id="-multi-protocol-engine--port-map"></a>
<p align="center">
  <img src="assets/header-protocols.png" alt="02 — Multi-Protocol Engine & Port Map" width="100%" />
</p>

<div align="center">
  <img src="assets/desktop-protocols.png" alt="Protocols & Port Architecture — Desktop View" width="100%" />
</div>

| Transport / Protocol | Port Binding | Architecture Role |
| :--- | :--- | :--- |
| **VLESS REALITY (xHTTP)** | `TCP 443` | Xray-core TLS 1.3 REALITY camouflage (default `www.yahoo.com` / `www.apple.com`) over xHTTP |
| **VLESS REALITY (Vision)** | `TCP 443` | XTLS Vision flow eliminating nested TLS overhead under strict DPI |
| **VLESS / VMess / Trojan WS TLS** | `TCP 443` | WebSocket over TLS compatible with CDN fronting and custom host headers |
| **Xray Non-TLS** | `TCP 80, 8080` | WebSocket non-TLS transport for payload injection setups |
| **HAProxy Multiplexer** | `TCP 80, 443, 8080, 8443, 8880` | High-performance front router splitting HTTP/WS upgrades, SSL, and Xray SNI flows |
| **OpenSSH & Dropbear** | `TCP 22` / `109, 143` | Standard OpenSSH and lightweight Dropbear SSH tunneling |
| **Async WS & WSS Proxies** | `127.0.0.1:9880, 4430` → `80, 443, 8880` | Python async WebSocket & SSL payload injection handlers |
| **UDP Custom** | `UDP 36712` (`DNAT 1–65535`) | Low-latency UDP transport for VoIP & gaming (excludes `53` and `5300`) |
| **DNSTT (SlowDNS)** | `UDP 53` → `5300` | Encapsulates SSH inside DNS queries via auto-delegated `NS` domain |
| **Dante SOCKS5** | `TCP 1080` (`127.0.0.1:1080`) | Authenticated SOCKS5 proxy backed by Linux system users |
| **Nginx Decoy** | `TCP 8081` | Fallback HTTP web target behind HAProxy |

<details>
<summary><strong>Supported REALITY SNI Presets (Switchable in Menu → [03] Domain &amp; SSL)</strong></summary>

- **Global CDN & Tech:** `www.yahoo.com` *(default)*, `www.apple.com` *(secondary)*, `www.bing.com`, `www.amazon.com`, `www.cloudflare.com`, `www.speedtest.net`, `www.microsoft.com`, `www.nvidia.com`, `www.samsung.com`, `www.intel.com`, `play.google.com`
- **CIS / Regional:** `storage.yandex.net`, `music.yandex.ru`, `www.ya.ru`, `www.kinopoisk.ru`, `www.ozon.ru`, `cdn7-02.cdn-vkvideo.com`
- **Europe / General:** `telegraph.co.uk`, `deepl.com`, `ikea.com`, `parisjetaime.com`, `vindobona.org`
- **Asia / Edge:** `www.lovelive-anime.jp`, `pl02.launch.tel`, `iping.ggff.net`

</details>

---

<a id="-terminal-hud--headless-cli-api"></a>
<p align="center">
  <img src="assets/header-dashboard.png" alt="03 — Terminal HUD & Headless CLI API" width="100%" />
</p>

Launch the interactive dashboard anytime by typing `menu` as `root` (auto-launches on interactive root SSH login).

<div align="center">
  <img src="assets/desktop-dashboard.png" alt="ImagiTech Terminal HUD & Interactive Menu — Desktop Showcase" width="100%" />
</div>

### Headless CLI Reference (`imagitech`)

Every dashboard operation is exposed programmatically via `/usr/local/bin/imagitech`:

```bash
# ── Account Provisioning ───────────────────────────────────────────────
imagitech user add <user> <pass> <days> [max_logins] [bw_limit_gb] [SSH|XRAY]
imagitech user trial <user> <pass> <hours> [max_logins] [bw_limit_gb] [SSH|XRAY]
imagitech user renew <user> <days>
imagitech user del <user>

# ── Domain, SlowDNS & TLS Certificates ─────────────────────────────────
imagitech config host <domain>          # Update primary Host (A) domain
imagitech config ns <domain>            # Update SlowDNS (NS) domain
imagitech config sni <domain>           # Switch Xray REALITY camouflage SNI
imagitech cert renew [domain]           # Force Let's Encrypt ECDSA renewal
imagitech cert status                   # Inspect active acme.sh certificates
imagitech dnstt renew                   # Regenerate SlowDNS server key pair

# ── Services, Trial API & Diagnostics ──────────────────────────────────
imagitech service restart <name|all>    # Restart managed unit(s)
imagitech trial-api [install|status|stop] [port] [secret]
imagitech sys online                    # Print live connected user snapshot
imagitech sys fail2ban                  # Install & enable Fail2Ban SSH jail

# ── Maintenance & Lifecycle ────────────────────────────────────────────
imagitech sys autoreboot <hours|HH:MM|0>
imagitech sys banner                    # Customize SSH login banner
imagitech sys backup                    # Create AES-256-CBC archive
imagitech sys backup_telegram           # Push backup archive to Telegram Bot
imagitech sys autobackup <1|2|0>        # Schedule automated cron backups
imagitech sys restore <archive_path>    # Restore users, domains & keys
imagitech sys update                    # Pull cloud update + run DB/Xray migrations
imagitech sys uninstall                 # Cleanly remove ImagiTech from VPS
```

---

<a id="-telegram-server-controller"></a>
<p align="center">
  <img src="assets/header-telegram.png" alt="04 — Telegram Server Controller" width="100%" />
</p>

Manage users, generate instant Xray/SSH trial links, swap REALITY SNIs, inspect server resources, and restart daemons directly from Telegram via `imagitech-telegram.service`.

<div align="center">
  <img src="assets/desktop-telegram.png" alt="Telegram Server Controller — Desktop Client View" width="100%" />
</div>

### Controller Pairing (`menu → [07] Settings`)

1. Create a bot token via `@BotFather` and retrieve your Telegram numeric chat ID.
2. Run `menu` → **`[07] Settings`** → **Configure Telegram Bot Controller**.
3. Enter your **Bot Token** and **Admin Chat ID** — `imagitech-telegram.service` starts automatically and locks controls strictly to your admin chat.
4. Send `/start` to your bot to open the inline control panel (**Add SSH**, **Add XRAY**, **Trial SSH**, **Trial XRAY**, **Renew**, **Online**, **User Info**, **Xray Links**, **Domain & SSL**, **Service Manager**, and **Reboot**).

---

<a id="-security-architecture--recovery"></a>
<p align="center">
  <img src="assets/header-security.png" alt="05 — Security, Architecture & Recovery" width="100%" />
</p>

### Active Session & Quota Enforcement (`daemon.py`)

- **30-Second Concurrent Login Guard:** Polls active SSH/Dropbear/Xray sessions every 30 seconds; accounts exceeding `max_logins` are locked and alerted via Telegram (when active).
- **Granular Bandwidth Accounting:** Tracks cumulative upload/download bytes via Xray's gRPC Stats API (`127.0.0.1:10085`) and kernel `/proc/io`, disconnecting users cleanly upon reaching their GB limit.
- **Ghost Process Reaper:** Detects expired or locked users still holding stale OS sessions, reaps lingering processes without alert spam, and cleans up system accounts.
- **TCP KeepAlives & BBR:** Pre-tuned sysctl BBR queue discipline (`fq` + `bbr`) and keepalives keep long-lived mobile/CDN connections stable across cloud NATs.
- **Tamper-Resistant Heartbeat Guard:** `imagitech-license-guard.path` monitors `/etc/cron.hourly/imagitech-heartbeat` and enforces license state transitions automatically.

### Supervised Services

| Subsystem | Systemd Unit | Responsibility |
| :--- | :--- | :--- |
| **Session Monitor** | `imagitech-monitor` | Python daemon enforcing session concurrency, quota limits, and expiry cleanup |
| **Xray Core** | `imagitech-xray` | Multi-protocol REALITY, Vision, VLESS, VMess, and Trojan proxy engine |
| **WebSocket Proxy** | `imagitech-ws` / `imagitech-wss` | Async Python WebSocket & SSL payload multiplexers |
| **Telegram Controller** | `imagitech-telegram` | Admin-authenticated inline bot controller (`telegram-controller.py`) |
| **DNSTT Server** | `imagitech-dnstt` | SlowDNS UDP `5300` (`UDP 53` redirect) tunnel server |
| **UDP Custom** | `imagitech-udp-custom` | Direct UDP `36712` port-hopping tunnel daemon |
| **Trial HTTP API** | `imagitech-trial-api` | Optional local HTTP endpoint (`imagitech trial-api install`) for automated trials |
| **License Guard** | `imagitech-license-guard.path` | Watches heartbeat cron integrity and syncs license state |
| **Core Routing & SSH** | `haproxy`, `dropbear`, `danted`, `nginx` | SNI multiplexer, Dropbear SSH, Dante SOCKS5, and Nginx decoy |

### Sandboxed Directory Structure

All configuration, runtime binaries, SQLite databases, cryptographic keys, and encrypted backups live cleanly under `/opt/imagitech/`:

```text
/opt/imagitech/
├── bin/
│   ├── imagitech_core             # Static multi-call C binary (symlinked to menu & imagitech)
│   ├── imagitech                  # CLI router script
│   ├── btop                       # Terminal resource monitor
│   └── speedtest                  # Ookla Speedtest CLI binary
├── core/
│   ├── database.db                # SQLite3 store (users, uuid, exp_date, max_logins, data_usage, data_limit, account_type)
│   ├── imagitech.conf             # Primary domain, NS domain, and port bindings
│   ├── telegram.conf              # Bot token and admin chat ID
│   ├── server_geo.env             # Cached IP geolocation & ISP label
│   ├── license.env                # Cached portal/bot license state
│   ├── online_users.txt           # Real-time online connection snapshot
│   └── keys/                      # dnstt.key/pub & reality.priv/pub/sid
├── lib/                           # db.sh, users.sh, system.sh, services.sh, installer_utils.sh
├── menus/                         # main_menu.sh, xray_menu.sh
├── services/
│   ├── monitor/                   # daemon.py, telegram-controller.py, backup_server.py
│   └── routing/                   # ws-proxy.py, wss-injector.py
├── xray/                          # xray binary & config.json
└── backups/                       # *.tar.gz.enc AES-256-CBC backup archives
```

### AES-256-CBC Backups & Disaster Recovery

| Backup Target | Command / Menu Path | Encryption / Transport |
| :--- | :--- | :--- |
| **Local Encrypted Archive** | `imagitech sys backup` *(or Menu `[06] → [01]`)* | OpenSSL `AES-256-CBC` with PBKDF2 saved to `/opt/imagitech/backups/` |
| **Telegram Instant Push** | `imagitech sys backup_telegram` *(or `[06] → [03]`)* | Dispatches archive directly to paired Admin Telegram chat |
| **Scheduled Cron Auto-Backup** | `imagitech sys autobackup <1\|2\|0>` *(or `[06] → [04]`)* | Automated daily/weekly scheduled snapshots |
| **ImagiTech Cloud Backup** | Menu `[06] → [05]` | Remote encrypted archive sync (`backup_server.py`) |

To restore on a replacement VPS, upload your `.tar.gz.enc` archive to `/opt/imagitech/backups/` and run:

```bash
imagitech sys restore /opt/imagitech/backups/imagitech_backup_YYYYMMDD.tar.gz.enc
```

Or decrypt manually on any Linux host:

```bash
openssl enc -d -aes-256-cbc -pbkdf2 -in imagitech_backup_YYYYMMDD.tar.gz.enc | tar xz
```

---

## Disclaimer & Links

This software is provided for lawful network administration, research, and personal privacy tunneling. Abuse involving spam, DDoS attacks, or unauthorized access is strictly prohibited.

<div align="center">
  <p>
    <strong>Client Portal &amp; Docs:</strong> <a href="https://pro.imagitech.online">pro.imagitech.online</a> &nbsp;·&nbsp;
    <strong>Licensing Bot:</strong> <a href="https://t.me/imagivpnbot">@imagivpnbot</a> &nbsp;·&nbsp;
    <strong>Channel:</strong> <a href="https://t.me/imagitech001">@imagitech001</a> &nbsp;·&nbsp;
    <strong>Developer:</strong> <a href="https://t.me/DR34_M3R">@DR34_M3R</a>
  </p>
</div>
