# LAN Monitor — Project Overview (Demo)

> Public overview of a **private** project. This repository is documentation only —
> it contains **no source code, no configuration, and no real data**. The real
> implementation is kept in a private repository.

A small, always-on **Raspberry Pi LAN appliance** that keeps an inventory of the
devices on a home network and presents it on a private, local-only dashboard.

## What it does

- Discovers devices with an **active ICMP reachability sweep** across the
  appliance's own directly-connected private subnets, then **enriches** what it
  found from the OS neighbor/ARP cache. Reachability only — nothing is probed
  beyond an ICMP echo.
- Serves a **loopback-only** dashboard (bound to `127.0.0.1`) viewed from another
  machine over an SSH tunnel — never exposed to the public internet.
- Runs unattended: a discovery cycle **every 15 minutes** and a daily summary
  report, both as user-level scheduled services.
- Optional, **opt-in** daily email/SMS summary (off by default).

## Key features

- ICMP reachability sweep plus neighbor-cache enrichment, producing a device
  inventory (IP / MAC / hostname / vendor).
- Device identity enrichment from a private, local trusted-device list
  (friendly names, owner, role, importance) plus local vendor lookup.
- Appliance-style console: device posture, alerts, reports, logs, and system
  health — designed as a personal tool, not a public service.
- Daily report generation with a dry-run-by-default notifier.

## Sweep coverage and cost

Measured on the live appliance, 2026-09-24:

- A cycle covers roughly 1,300 addresses — a **/22** main network and a **/24**
  guest network.
- Concurrency is a bounded worker pool set by environment variable. Raising it
  from 16 to 64 workers cut the sweep phase from about 78 seconds to about 20.
- Devices seen per cycle went from roughly 25 to 41.

## Privacy & security posture

- **Loopback-only** dashboard/API (`127.0.0.1`); no `0.0.0.0` binding; access via
  SSH tunnel only.
- **Reachability only.** The sweep sends ICMP echo and nothing else: no port
  scanning, no OS/deep fingerprinting, no vulnerability checks, no
  credential/default-password checks, no password guessing.
- **Private ranges only.** Targets are restricted to the appliance's own
  directly-connected RFC1918 subnets and are refused above a size ceiling;
  public IP space is never enumerated.
- Notifications are **dry-run by default**; real sending is opt-in via private
  local config only. Recipients and credentials are never displayed.
- Private runtime data (inventory exports, logs, reports, trusted-device list,
  environment files) is never committed and is not part of this repo.

## Technologies

- Python (standard-library HTTP server; no heavy web framework)
- Vanilla HTML/CSS/JS dashboard (zero external/CDN assets)
- Linux `ip neigh` / `arp` (read-only) and ICMP echo via `ping`; systemd user
  services & timers
- Raspberry Pi OS Lite (64-bit)

## Notes

- The real source code and commit history are **private**.
- Any screenshots or examples in this overview are **sanitized/mock** — no real
  MAC addresses, IP addresses, hostnames, or personal data.

See [`docs/architecture.md`](docs/architecture.md) for a high-level architecture summary.
