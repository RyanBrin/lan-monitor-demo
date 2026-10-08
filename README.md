# LAN Monitor — Project Overview (Demo)

> Public overview of a **private** project. This repository is documentation only:
> it contains **no source code, configuration, credentials, or real inventory data**.

LAN Monitor is a small Linux appliance that maintains an inventory of assets visible on
networks its operator is authorized to administer. The default mode is passive: it reads
the host operating system's neighbor/ARP cache and does not send discovery traffic.

## What it does

- Builds an inventory from the OS neighbor cache, including locally available address,
  hostname, and vendor metadata.
- Tracks additions and absences over time and produces bounded summary reports.
- Sends its inventory to the private Nexus platform over an authenticated connection.
- Serves local health and inventory APIs on loopback for access through an SSH tunnel.
- Runs unattended through user-level services and scheduled jobs.

## Discovery modes

### Default: passive inventory

The standard configuration reads `ip neigh` or `arp -a`. It requires no root access,
does not probe endpoints, and does not perform port scans, fingerprinting, vulnerability
checks, or credential tests.

### Extended: explicit opt-in

Active discovery and deeper service inspection are separate capabilities. They remain
disabled by default, require explicit configuration and elevated tooling, and must only
be used on networks the operator is authorized to scan.

## Architecture

```text
OS neighbor cache -> deterministic inventory -> local history and reports
                                             -> authenticated push to the private platform
                                             -> loopback-only API
```

## Technologies

- Python on Raspberry Pi OS/Linux
- OS neighbor-cache interfaces for default discovery
- Vanilla HTML/CSS/JavaScript for local status surfaces
- User-level services and timers

## Privacy and security posture

- No network ranges, device counts, IP or MAC addresses, hostnames, or trusted-device
  labels are published here.
- Dashboard and APIs bind to loopback rather than a public interface.
- Active scanning is off by default and restricted to explicitly authorized networks.
- Runtime inventories, logs, reports, notification recipients, and credentials are never
  committed.

See [`docs/architecture.md`](docs/architecture.md) for a high-level architecture summary.
