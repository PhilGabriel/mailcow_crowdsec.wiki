# Architecture

> ⚠️ **ALPHA SOFTWARE** — This project is experimental and not yet stable for general use. Test in a non-production environment first.


## Overview

CrowdSec for Mailcow consists of two components:

1. **CrowdSec (Docker container)** — runs alongside Mailcow, reads container logs via the Docker socket, detects attacks, and serves ban decisions via its Local API (LAPI)
2. **Firewall Bouncer (host service)** — a systemd service that queries the LAPI and manages iptables/nftables rules to block attackers

```
Mailcow Containers (Postfix, Dovecot, Nginx, Rspamd, SOGo)
         │  logs via Docker socket
         ▼
  ┌─────────────────┐        ┌──────────────────────────┐
  │   CrowdSec      │◄──────►│  CrowdSec Central API    │
  │  Log Processor   │        │  (community blocklist)   │
  │  + LAPI (Docker) │        └──────────────────────────┘
  └────────┬────────┘
           │  ban decisions via API (:8082)
           ▼
  ┌─────────────────┐
  │  Firewall       │
  │  Bouncer (host) │──► iptables / nftables DROP
  └─────────────────┘
```

## Why is the bouncer on the host?

The firewall bouncer manipulates iptables/nftables rules directly. Running it as a host service is the [official CrowdSec recommendation](https://docs.crowdsec.net/u/bouncers/firewall/) because:

- No privileged Docker container needed
- Direct access to the host's network stack
- Managed by systemd (auto-start, auto-restart, logging)
- More reliable than running in a container with `network_mode: host`

## Port mapping

| Port | Binding | Purpose |
|------|---------|---------|
| 8082 | 127.0.0.1 only | LAPI — exposed to host for the firewall bouncer |
| 8080 | internal only | LAPI inside the Docker network |

The LAPI is **never** exposed to the public internet. It's bound to localhost only.

## Log flow

1. Mailcow containers write logs to Docker's log driver (stdout/stderr)
2. CrowdSec reads these logs via the Docker socket (`/var/run/docker.sock`)
3. Parsers extract structured data (IPs, usernames, actions)
4. Scenarios detect patterns (e.g., 5 failed logins in 30 seconds)
5. Decisions (bans) are created in the LAPI database
6. The firewall bouncer polls the LAPI every few seconds
7. New bans are translated into iptables/nftables DROP rules

## Collections installed

| Collection | Protects against |
|------------|-----------------|
| `crowdsecurity/nginx` | Web brute-force, path scanning, admin probing |
| `crowdsecurity/base-http-scenarios` | Generic HTTP attacks |
| `crowdsecurity/postfix` | SMTP brute-force, relay abuse |
| `crowdsecurity/dovecot` | IMAP/POP3 brute-force |
| `crowdsecurity/sshd` | SSH brute-force |

## Community blocklist

CrowdSec automatically connects to the Central API (CAPI) and receives a curated blocklist of known-bad IPs. This is a unique advantage over fail2ban — you benefit from the collective intelligence of all CrowdSec users worldwide.

No account is required for the community blocklist. It's enabled by default.
