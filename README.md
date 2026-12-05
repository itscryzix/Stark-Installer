<div align="center">

# Stark Coder Guides

**Your VPS. Your panel. Your game servers.**

A step-by-step toolkit for preparing a Linux VPS, installing the Pterodactyl Panel, and setting up a Wings node.

![Bash](https://img.shields.io/badge/Shell-Bash-121826?style=flat-square&logo=gnubash&logoColor=white)
![Linux](https://img.shields.io/badge/Platform-Linux-121826?style=flat-square&logo=linux&logoColor=white)
![Pterodactyl](https://img.shields.io/badge/Panel-Pterodactyl-0e7490?style=flat-square)
![Stark Coder](https://img.shields.io/badge/Guides-Stark%20Coder-2563eb?style=flat-square)

[Getting started](#getting-started) · [Configuration](#configuration) · [Useful commands](#useful-commands) · [Credits](#credits--copyright)

</div>

---

## What's inside

| Script | Purpose | Highlights |
| :--- | :--- | :--- |
| [`fix.sh`](fix.sh) | Prepare the VPS | Package repair, Docker installation, and command-line utilities |
| [`install-panel.sh`](install-panel.sh) | Install the control panel | PHP, MariaDB, Redis, nginx, database setup, admin account, and TLS |
| [`node.sh`](node.sh) | Configure a Wings node | Panel-local setup, allocations, Wings configuration, Docker network repair, and live logs |

```text
01 / PREPARE             02 / INSTALL             03 / CONNECT
     fix.sh        →         install-panel.sh  →       node.sh
     VPS bootstrap          Pterodactyl Panel          Wings node
```

## Before you start

- Use a Linux VPS with Bash, `systemd`, and root or `sudo` access.
- For the complete three-script workflow, use a Debian/Ubuntu-based system: `fix.sh` uses `apt`.
- Have an internet connection and your panel and node domain names ready.
- Configure the required DNS records or tunnel before node setup.
- Download the three scripts into the same directory on your VPS, then open a terminal there.

The panel installer is intended for a fresh VPS. The node script runs **on the panel VPS** and accesses the installed panel directly; it does not require an API key.

## Getting started

### 01 — Prepare your VPS

**Run the fix script first.**

```bash
sudo bash fix.sh
```

This runs package-repair steps, installs Docker, and installs utilities including `curl`, `sudo`, `nano`, and system-information tools.

The bootstrap writes `/etc/docker/daemon.json` with the `vfs` storage driver and restarts Docker. Check the script's final summary before continuing.

### 02 — Install the panel

```bash
sudo env KTS_BRAND="Stark Coder" bash install-panel.sh
```

Follow the prompts for:

1. Your panel domain and TLS mode.
2. Your administrator email, username, and password.
3. The remaining installation settings.

The installer configures the panel's services, database, queue worker, and scheduler. Its default credential-file location is:

```text
/root/kts-panel-credentials.txt
```

Use the panel URL printed in the installation summary to sign in.

### 03 — Set up your node

Run this on the same VPS where the panel is installed:

```bash
sudo env KTS_BRAND="Stark Coder" bash node.sh
```

Enter your panel and node domains, then answer whether Wings is behind a proxy or tunnel. The script installs Wings, creates a node and allocations, writes its configuration, and attempts Docker network repair.

It finishes by streaming Wings logs. Press **Ctrl+C** to leave the log view.

## Configuration

The scripts retain their `KTS_` environment-variable names. Use `sudo env` to pass custom values when starting a script.

| Variable | Applies to | Default | Purpose |
| :--- | :--- | :--- | :--- |
| `KTS_BRAND` | Panel + node | `KTS Host` | Display/application brand; the commands above use `Stark Coder` |
| `KTS_PANEL_DIR` | Panel + node | `/var/www/pterodactyl` | Panel installation directory |
| `KTS_NO_ANIM` | Panel + node | `0` | Set to `1` to disable animations |
| `KTS_ANIM` | Fix | Automatic | Set to `0` to disable animation |
| `KTS_PHP_VER` | Panel | `8.3` | PHP version |
| `KTS_NODE` | Node | `KTS-01` | Node name |
| `KTS_RAM` | Node | `256000` | Advertised node memory in MB |
| `KTS_DISK` | Node | `80000` | Advertised node disk capacity in MB |
| `KTS_PORTS` | Node | `25565-25600` | Allocation port range |

**Set node memory and disk values to match your VPS.** These settings describe capacity in the panel; they do not add physical resources.

For example, customize the node name and allocation range:

```bash
sudo env \
  KTS_BRAND="Stark Coder" \
  KTS_NODE="Stark-01" \
  KTS_PORTS="25565-25575" \
  KTS_NO_ANIM=1 \
  bash node.sh
```

<details>
<summary><strong>Run the setup without animations</strong></summary>

```bash
# VPS preparation
sudo env KTS_ANIM=0 bash fix.sh

# Panel installation
sudo env KTS_BRAND="Stark Coder" KTS_NO_ANIM=1 bash install-panel.sh

# Node setup
sudo env KTS_BRAND="Stark Coder" KTS_NO_ANIM=1 bash node.sh
```

</details>

## Useful commands

| Task | Command |
| :--- | :--- |
| Check Wings | `sudo systemctl status wings --no-pager` |
| Follow Wings logs | `sudo journalctl -u wings -f` |
| Restart Wings | `sudo systemctl restart wings` |
| Check Docker | `sudo systemctl status docker --no-pager` |
| List Docker networks | `sudo docker network ls` |
| Check nginx configuration | `sudo nginx -t` |

### Key locations

```text
/var/www/pterodactyl/              Default panel directory
/etc/pterodactyl/config.yml        Wings configuration
/etc/docker/daemon.json           Docker daemon configuration
/etc/certs/                       Default node certificate directory
/root/kts-panel-credentials.txt    Default panel credential file
```

## Credits & copyright

- **Stark Coder** — guide presentation and README branding.
- **Stark / Stark Studio !** — original guide credit retained from the previous README.
- **Pterodactyl** — the upstream panel and Wings project.

Copyright © 2026 **Stark Coder** — README design and original documentation additions.
Third-party projects and pre-existing material retain their respective ownership and license terms.

---

<div align="center">

**Stark Coder**  
Prepare · Install · Connect

</div>
