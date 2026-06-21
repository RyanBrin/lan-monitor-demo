# LAN Monitor — Project Overview (Demo)

> Public overview of a **private** project. This repository is documentation only —
> it contains **no source code, no configuration, and no real data**. The real
> implementation is kept in a private repository.

A small, always-on **Raspberry Pi LAN appliance** that keeps a passive inventory
of devices on a home network and presents it on a private, local-only dashboard.

## What it does

- Builds a device inventory **passively** from the OS neighbor/ARP cache — no
  active network probing.
- Serves a **loopback-only** dashboard (bound to `127.0.0.1`) viewed from another
  machine over an SSH tunnel — never exposed to the public internet.
- Runs unattended: an hourly inventory refresh and a daily summary report via
  user-level scheduled services.
- Optional, **opt-in** daily email/SMS summary (off by default).

## Key features

- Safe, passive neighbor-cache inventory (IP / MAC / hostname / vendor).
- Device identity enrichment from a private, local trusted-device list
  (friendly names, owner, role, importance) plus local vendor lookup.
- Appliance-style console: device posture, alerts, reports, logs, and system
  health — designed as a personal tool, not a public service.
- Daily report generation with a dry-run-by-default notifier.

## Privacy & security posture

- **Loopback-only** dashboard/API (`127.0.0.1`); no `0.0.0.0` binding; access via
  SSH tunnel only.
- **Explicitly inventory-only.** No port scanning, OS/deep fingerprinting,
  vulnerability checks, credential/default-password checks, password guessing, or
  public-IP scanning.
- Notifications are **dry-run by default**; real sending is opt-in via private
  local config only. Recipients and credentials are never displayed.
- Private runtime data (inventory exports, logs, reports, trusted-device list,
  environment files) is never committed and is not part of this repo.

## Technologies

- Python (standard-library HTTP server; no heavy web framework)
- Vanilla HTML/CSS/JS dashboard (zero external/CDN assets)
- Linux `ip neigh` / `arp` (read-only), systemd user services & timers
- Raspberry Pi OS Lite (64-bit)

## Notes

- The real source code and commit history are **private**.
- Any screenshots or examples in this overview are **sanitized/mock** — no real
  MAC addresses, IP addresses, hostnames, or personal data.

See [`docs/architecture.md`](docs/architecture.md) for a high-level architecture summary.
