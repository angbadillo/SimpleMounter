<p align="center">
  <img src="icon.png" width="128" alt="SimpleMounter icon">
</p>
<p align="center">
  <a href="https://github.com/angbadillo/SimpleMounter/releases/latest"><b>⬇︎&nbsp;Download for macOS (.dmg)</b></a>
</p>

# SimpleMounter

A lightweight macOS menu-bar app to mount **SFTP, FTP/FTPS, WebDAV, OneDrive and Google
Drive** as volumes in Finder, powered by [rclone](https://rclone.org) and its built-in NFS
mount (no macFUSE, no kernel extension, no reboot).

SimpleMounter is **freeware**, created by **Buscarruidos** in 2026.

## Features
- Menu-bar app (no Dock icon) with a per-connection status: 🟢 mounted / 🟡 connecting / ⚪️ not mounted
- One-click mount / unmount, "Open in Finder", and per-connection logs
- Native **Add connection** form — no Terminal needed
  - SFTP / FTP / FTPS with explicit or implicit TLS
  - WebDAV (Nextcloud, ownCloud, SharePoint, generic servers)
  - Google Drive / OneDrive via in-app browser OAuth
- **Edit** any connection (host, user, port, password, TLS) from the menu or Preferences
- Each service has its own color — OneDrive dark blue, Google Drive yellow-orange,
  FTP red, SFTP teal — shown bright when mounted and dimmed when not
- Auto host-key pinning for new SFTP connections (TOFU, protects against MITM)
- Auto-remount watchdog: connections that drop are remounted in the background
- Free-space display per mounted connection
- Mount settings tuned for snappy Finder browsing: full VFS read cache, long directory
  cache with change polling (Drive/OneDrive), kernel attribute caching, read-ahead
- Preferences: open at login, notifications, auto-mount per connection, custom mounts folder
- Universal binary — runs natively on Apple Silicon and Intel

## Requirements
- macOS 13 or later
- [rclone](https://rclone.org) — `brew install rclone`
  (the app finds it under `/opt/homebrew/bin` on Apple Silicon or `/usr/local/bin` on Intel)

## Build
```bash
./package.sh        # builds a universal binary and produces SimpleMounter.app
open SimpleMounter.app
```
A sky-blue drive icon appears in the menu bar.

## Usage
1. **Add connection…** → choose the type and fill in the details.
   - SFTP / FTP / FTPS: host, user, port, password (and TLS mode for FTP).
   - WebDAV: full URL (e.g. `https://cloud.example.com/remote.php/webdav`), user,
     password and the server type (Nextcloud / ownCloud / SharePoint / generic).
   - Google Drive / OneDrive: click **Connect with browser** and authorize in your browser.
2. Each connection shows up in the menu with a status dot.
3. Per-connection submenu: **Mount**, **Unmount**, **Open in Finder**, **Edit…**, **View log**,
   **Reconnect** (cloud accounts), **Remove…**.
4. Volumes are mounted under `~/Mounts/<name>`.

## Notes
- Per-mount logs live at `~/Library/Logs/SimpleMounter/<name>.log`.
- Credentials and OAuth tokens are stored by rclone in `~/.config/rclone/rclone.conf`
  (obscured, and readable only by your user) — not by this app. SimpleMounter never
  passes secrets as process arguments, so they can't be snooped via `ps`.
- The read cache lives in `~/Library/Caches/rclone` (capped at 5 GB per mount).
- Changes made from another machine can take up to ~30 s to appear on Drive/OneDrive
  (change polling) and up to 15 min on SFTP/FTP (directory cache lifetime).
- The app is ad-hoc signed. On first launch on another Mac, right-click → Open, or allow it
  under System Settings → Privacy & Security.
- Versioning: releases are numbered `0.MMDD` from the build date (e.g. `0.1202` for
  December 2 — the current release). `package.sh` stamps it automatically — don't edit
  versions by hand.

## Movistar Cloud / O2 Cloud (Spain)

Movistar Cloud (`micloud.movistar.es`) has **no official WebDAV endpoint or public API**,
so no app can talk to it directly — the community bridges it with a local proxy that
translates WebDAV ↔ Movistar's private API:

1. Run [MovistarWebDAVProxy](https://github.com/uniextra/MovistarWebDAVProxy) with Docker
   (`docker compose up -d`), open its panel at `http://localhost:5000` and link your
   Movistar account (SMS code). Set `WEBDAV_USER` / `WEBDAV_PASSWORD` in its config.
2. In SimpleMounter: **Add connection… → WebDAV**, URL `http://localhost:5050`,
   the user/password you set in the proxy, server type **ownCloud**.

The proxy keeps the Movistar session alive; note Movistar caps single files at 4 GB,
and **Docker and the proxy must stay running** for the volume to work — if you don't
want a background service, there is currently no way to mount Movistar Cloud.
A native `movistarcloud` backend for rclone is
[in progress](https://github.com/rclone/rclone/pull/9191) — once it ships, the proxy
won't be needed.

## Start at login
Toggle **Open at login** in Preferences (uses `SMAppService`), or add `SimpleMounter.app`
under System Settings → General → Login Items.

## Tech
Swift + AppKit (menu bar) and SwiftUI (windows). rclone does the heavy lifting: backends,
authentication, and the NFS mount. This app is a thin, native layer on top.

## License
Freeware — released under the [MIT license](LICENSE). © 2026 Buscarruidos.
