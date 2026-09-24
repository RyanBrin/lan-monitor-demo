# Architecture (high level)

> Sanitized overview only. No source, no config, no real data.

## Components

- **Sweep** — an ICMP echo pass over the appliance's own directly-connected
  private subnets, with bounded concurrency and a range-size ceiling. Its only
  job is to make reachable hosts resolve into the kernel neighbor cache.
- **Collector** — reads the kernel neighbor/ARP cache (read-only) and produces a
  device list (IP / MAC / hostname / vendor).
- **Identity layer** — merges the collected data with a private, local
  trusted-device list and a local vendor (OUI) lookup to produce friendly display
  names, owner, role, and an identity-confidence hint.
- **Export** — writes a stable local inventory snapshot consumed by the dashboard
  and reports (kept out of version control).
- **Report generator** — builds a daily summary (counts, new/unknown devices,
  important-missing devices, freshness) as JSON + Markdown.
- **Notifier** — formats summaries and, only when explicitly enabled in private
  local config, delivers email/SMS; dry-run by default.
- **Dashboard/API** — a loopback-only read-only HTTP service that aggregates the
  above into a single appliance console.

## Data flow

```
ICMP sweep ──> neighbor cache ──> collector ──> identity enrichment ──> local inventory export
                                                                             │
                                             ┌───────────────────────────────┼───────────────┐
                                             ▼                               ▼               ▼
                                       daily report                    dashboard/API     (opt-in)
                                       (JSON + Markdown)               127.0.0.1 only     notifier
```

## Runtime

- A discovery cycle every 15 minutes and a daily report run as **user-level**
  scheduled services (no root required for normal operation).
- Sweep concurrency is set by environment variable, so the cost of a cycle can be
  tuned without a code change.
- The dashboard is reached from a workstation via an **SSH tunnel** to the
  loopback port.

## Boundaries

- ICMP echo only. No port scanning, OS/deep fingerprinting, vulnerability checks,
  credential/default-password checks, password guessing, or public-IP scanning.
- Sweep targets are private RFC1918 addresses on directly-connected subnets, and
  an oversized range is refused rather than enumerated.
- No public exposure; loopback bind only.
- Secrets and private runtime data are never committed.
