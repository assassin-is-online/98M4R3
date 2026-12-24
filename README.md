<div align="center">

```text
 █████╗   █████╗   ███╗   ███╗ ██╗  ██╗ ██████╗
██╔══██╗ ██╔══██╗  ████╗ ████║ ██║  ██║ ╚════██╗
╚██████║ ╚█████╔╝  ██╔████╔██║ ███████║  █████╔╝
 ╚═══██║ ██╔══██╗  ██║╚██╔╝██║ ╚════██║  ╚═══██╗
 █████╔╝ ╚█████╔╝  ██║ ╚═╝ ██║      ██║ ██████╔╝
 ╚════╝   ╚════╝   ╚═╝     ╚═╝      ╚═╝ ╚═════╝
```

# 98M4R3 — ViciDial Deployment Console

**A standalone, menu-driven deployment and restore toolkit for ViciDial servers.**

[![Version](https://img.shields.io/badge/version-1.3.11-22c55e?style=for-the-badge)](https://github.com/assassin-is-online/98M4R3)
[![Bash](https://img.shields.io/badge/bash-4%2B-1e293b?style=for-the-badge&logo=gnubash&logoColor=white)](https://www.gnu.org/software/bash/)
[![Platform](https://img.shields.io/badge/platform-Linux-f59e0b?style=for-the-badge&logo=linux&logoColor=white)](https://www.kernel.org/)
[![ViciDial](https://img.shields.io/badge/ViciDial-2.14-0ea5e9?style=for-the-badge)](https://www.vicidial.com/)

</div>

---

## ✨ Overview

**98M4R3** is a single-file Bash console that packages the complete ViciDial
deployment workflow into one interactive tool. The deployment engines are
embedded inside the script, so no extra files are required on the server.

It probes every option with a dry run first, shows exactly what is available,
and applies only the options you choose — with an independent backup and
rollback script for each one.

> [!NOTE]
> Designed for a freshly deployed ViciDial web node. Run as **root**.
>
> The webphone brands as **DEAD COW PHONE** and is laid out for the
> standard ViciDial webphone iframe (**408 x 228px**). Its web folder and entry
> file are now `dcp/dcp.php`.

### Highlights

- 🧩 **Single-file installer** — all deploy engines embedded and SHA-256 verified at startup
- 🔍 **Dry-run first** — every option is probed before anything is changed
- 🛡️ **Independent backups** — each applied option gets its own backup and `rollback.sh`
- 🎛️ **Nine deployment options** — from admin defaults to DEAD COW PHONE and dialer-wide branding
- ♻️ **Built-in restore** — restore features, DEAD COW PHONE, logos, or the Dial Level Controller from backups
- 🎨 **Custom branding** — logo URL or local file, transparent logos, and favicons
- 📐 **ViciDial iframe ready** — two-column layout keeps the rounded 408 x 228px phone card, clips the parent ViciDial wrapper and iframe to matching rounded corners, and preserves the realtime-report webphone toggle link
- 🎧 **Reliable WebRTC audio** — Google STUN plus a local coturn TURN relay (TLS/TCP 5350, UDP/TCP 3479) with time-limited credentials
- 🤖 **Automation-ready** — non-interactive mode with `--yes --select ...`

---

## 🚀 Quick Start

### Option A — Clone the repository

```bash
git clone https://github.com/assassin-is-online/98M4R3.git
cd 98M4R3
chmod 700 98M4R3
sudo ./98M4R3
```

### Option B — Download the single script

```bash
curl -fsSLO https://raw.githubusercontent.com/assassin-is-online/98M4R3/main/98M4R3
chmod 700 98M4R3
sudo ./98M4R3
```

### Non-interactive example

```bash
sudo ./98M4R3 --yes --select 1,3,9 --domain dialer.example.com
```

### Dry run only

```bash
sudo ./98M4R3 --dry-run
```

---

## 🧭 First Run Walkthrough

1. **Server detection** — the console detects the ViciDial web root, `agc`
   directory, `VB-firewall`, database, and dialer web root automatically.
2. **Public domain** — enter the dialer FQDN (for example
   `dialer.example.com`), or leave it blank to skip domain-linked steps.
3. **Logo image** — optionally provide an image URL or absolute local path;
   leave blank to keep the bundled default logo.
4. **Dry-run checks** — all 9 deployment options are probed and shown as
   `ready` or `not available` with the reason.
5. **Select options** — for example `1,3,7,8,9`, `all`, or `10` to restore.
6. **Apply** — each selected option runs independently with its own backup,
   log, and rollback script.
7. **DEAD COW PHONE** — if option 9 was applied, the console prints the full PHP
   link and offers to update **MODIFY SYSTEM SETTINGS → Webphone URL**.

---

## 🛠️ Deployment Options

| # | Option | What it does |
|---:|---|---|
| 1 | **Admin `options.php`** | Real-time refresh rate (`RS_RR`) plus admin display defaults and stats |
| 2 | **Agent `options.php`** | Agent screen defaults and volume controls |
| 3 | **DynPortal** | Welcome and admin redirect URLs |
| 4 | **Crontab** | SIP reload job and `@reboot` spool permissions |
| 5 | **Firewall** | Removes the `https` service — 443 becomes whitelist-only |
| 6 | **IP Whitelist Manager** | Database column, admin page, menu entry, and `VB-firewall` fix |
| 7 | **LIST ID / LIST NAME** | Adds LIST ID and LIST NAME columns to the Real-Time Main Report (level 8+) |
| 8 | **Dial Level Controller** | Per-campaign automatic dial level panel |
| 9 | **DEAD COW PHONE + branding** | Webphone deployment, TURN relay, favicon, and dialer-wide logo rebranding |
| 10 | **Restore from backups** | Restore features, DEAD COW PHONE, branding, or Dial Level Controller |

> [!IMPORTANT]
> **Option 10 (Restore) must be selected alone.** It launches the embedded
> restore utility instead of a deployment engine.

---

## 💻 Command-Line Usage

```text
./98M4R3
./98M4R3 --dry-run
./98M4R3 --yes --select 1,3,9 --domain dialer.example.com
./98M4R3 --select 10
```

### Options

| Flag | Description |
|---|---|
| `--webroot DIR` | ViciDial web root (auto-detected) |
| `--agcroot DIR` | Agent web root (default: sibling `agc`) |
| `--dialer-webroot DIR` | Dialer domain root containing `vicidial/`, `agc/`, `dcp/` |
| `--dynportal-dir DIR` | Directory containing DynPortal `defaults.inc.php` |
| `--firewall FILE` | Path to `VB-firewall` (default: `/usr/bin/VB-firewall`) |
| `--db NAME` | MySQL database (default: from `/etc/astguiclient.conf`) |
| `--table NAME` | IP whitelist table (default: `vicidial_ip_list_entries`) |
| `--domain FQDN` | Public domain for links and DynPortal |
| `--logo-url URL\|PATH` | Custom logo image (`http(s)`, `file://`, or absolute local path) |
| `--rs-rr N` | Real-time refresh rate (default: `4`) |
| `--select LIST` | Preselect options, e.g. `1,3,9`, `10`, or `all` |
| `--yes`, `-y` | Non-interactive mode (requires `--select`) |
| `--dry-run` | Probe options and show the menu without changing anything |
| `--update-webphone` | With `--yes`: update Webphone URL without asking |
| `--no-webphone` | Never update the Webphone URL |
| `--no-color` | Disable terminal colours |
| `-h`, `--help` | Show built-in help |

### Exit codes

| Code | Meaning |
|---:|---|
| `0` | Success, dry run, or user quit |
| `1` | One or more selected options failed |
| `2` | Usage or preflight error |

---

## 🎨 DEAD COW PHONE & Branding

When **option 9** is applied:

- DEAD COW PHONE is deployed under the dialer web root.
- A custom logo can be taken from an image URL, `file://` URL, or absolute
  local path.
- Supported image formats include PNG, JPEG, GIF, and WebP. SVG works when
  ImageMagick is available.
- The script generates the DEAD COW PHONE header logo, dialer logo variants, and
  favicons (including `apple-touch-icon.png`).
- Generated PNG/GIF assets use a transparent background. JPEG targets receive
  a white background because JPEG does not support transparency.
- The console finds `dcp.php`, builds the full `https://...` link, and
  asks before updating `system_settings.webphone_url`.
- A `system_settings` database dump is saved in the run directory before the
  Webphone URL is changed.
- User-group Webphone URL overrides are reported but not modified.

> [!TIP]
> For dark dialer themes, use a light or brightly coloured logo. The header
> logo is displayed on a transparent background without a plate.

### Audio & NAT traversal (STUN + TURN)

DEAD COW PHONE uses WebRTC for call audio and is configured to work on restrictive networks:

- **STUN:** `stun:stun.l.google.com:19302` for public address discovery
- **TURN fallback:** local `coturn` relay configured by option 9:
  - `turns:<hostname>:5350?transport=tcp`
  - `turn:<hostname>:3479?transport=tcp`
  - `turn:<hostname>:3479?transport=udp`
- Time-limited TURN credentials are generated per page load from `/etc/dcp/turn-secret`
- The `coturn-secure` service is installed and configured automatically


---

## ♻️ Restore from Backups

Choose option **10** from the interactive menu:

```text
98M4R3 Restore
  [1] Full restore (features + DEAD COW PHONE + branding)
  [2] DEAD COW PHONE / branding only
  [3] Dial Level Controller only
  [4] List available backups
  [q] Quit
```

Or launch it directly:

```bash
./98M4R3 --select 10
```

### What restore covers

- Full feature rollback from a `vicidial-feature-install-*` run
- DEAD COW PHONE / CyburPhone / logo / favicon restoration from backups
- Dial Level Controller rollback

> [!WARNING]
> Restore does **not** revert `system_settings.webphone_url`. If a
> `system_settings_before_webphone.sql` dump exists in the run folder, use it
> to restore the previous value, or update it manually in
> **ADMIN → System Settings → Webphone URL**.

---

## 📁 Backups, Logs & Rollback

| Location | Contents |
|---|---|
| `/root/98M4R3-<timestamp>-<pid>/` | `probe-N.log`, `apply-N.log`, Webphone URL DB dump |
| `/root/vicidial-feature-install-<timestamp>/` | Feature backups, `rollback.sh`, `changes.diff`, `install.log`, DEAD COW PHONE backups |
| `/root/vicidial-dial-level-<timestamp>.*/` | Dial Level backups, `rollback.sh`, `changes.diff` |

Each option is idempotent and reports “no change” when the requested state is
already present.

---

## 🛡️ Safety

- Every deployment option is probed with a dry run before changes are made.
- Unavailable options are reported with a reason and never block other options.
- A failure in one option does not stop the remaining options.
- Each applied option creates its own backup set and rollback script.
- Custom logos are downloaded (max 15 MB) and validated before use.
- The embedded payload is verified with SHA-256 before execution.
- Database credentials and passwords are not printed in normal output.
- Nothing is applied unless you select it and confirm.

---

## 📋 Requirements

- **Root access** on the ViciDial web node
- **Bash 4+**
- **PHP 7.x / 8.x**
- `tar`, `base64`, `sha256sum`, `awk`, `find`, MySQL client
- `curl` or `wget` for remote logo URLs
- Optional: **ImageMagick** (`convert`) or **PHP GD** for custom logo conversion
- `perl` and `VB-firewall` for whitelist/firewall options
- `crontab` for the crontab option

The patch set has been validated against **ViciDial 2.14-48 / AST 2.14-120**.
The dial-level anchors also target **2.14-49 / AST 2.14-122–123** — always run
`--dry-run` first on a different build. If a target file differs, the affected
option is marked unavailable before any change.

---

## 🩺 Troubleshooting

| Symptom | Cause / fix |
|---|---|
| Option 3 unavailable | DynPortal `defaults.inc.php` not found — pass `--dynportal-dir DIR` |
| Option 5 unavailable | `firewalld` is not running — start it or skip the option |
| Option 7 / 8 unavailable | ViciDial report file differs from expected snippets — review `probe-N.log` |
| Option 9 unavailable | Logo URL unreachable, local path unreadable, or image conversion failed — check `probe-9.log` |
| “no available options in `--select`” | All selected options failed probes — run `--dry-run` to inspect |
| Webphone URL not updated | Unattended mode needs `--update-webphone`, or check database access |
| Restore unavailable | No backups found under `/root` |
| Custom logo looks blurry | Use a higher-resolution PNG/SVG and install ImageMagick or PHP GD |
| Dark-mode logo disappears | Use a light or coloured logo — no background plate is added |

---

## 📜 Version

**98M4R3 v1.3.11**

```text
SHA256 (98M4R3):
2aaa316f3579fdb8b4f90baf1c9c3bf2f42ba72d2604b28b3c27626cfa9ba161
```

The embedded deployment engines retain their original copyright headers. The
DEAD COW PHONE webphone is distributed under the **GNU Affero General Public License
v3**; see the `LICENSE` file included with the DEAD COW PHONE application.

<div align="center">

**Built for ViciDial administrators who want a repeatable, safe, and fast deployment.**

</div>
