# Requirements

> ⚠️ **ALPHA SOFTWARE** — This project is experimental and not yet stable for general use. Test in a non-production environment first.


## System requirements

| Requirement | Details |
|-------------|---------|
| **OS** | Debian 11+ / Ubuntu 20.04+ |
| **Docker** | 20.10+ |
| **Docker Compose** | v2 (plugin, not standalone `docker-compose`) |
| **Root access** | Required for bouncer installation and iptables |
| **RAM** | ~100–200 MB additional for CrowdSec |
| **Disk** | ~500 MB for CrowdSec image + database |

## Mailcow requirements

- Mailcow running via the official `docker-compose.yml`
- Default Docker network: `mailcowdockerized_mailcow-network`
- Default container name format: `mailcowdockerized-<service>-mailcow-1`

## How to check

```bash
# Docker version
docker --version

# Docker Compose version (must be v2)
docker compose version

# Mailcow network name
docker network ls | grep mailcow

# Mailcow container names
docker ps --format '{{.Names}}' | grep mailcow
```

## Firewall backend

The firewall bouncer supports both **iptables** and **nftables**. Check which one your system uses:

```bash
iptables --version
# "(nf_tables)" → nftables backend → install crowdsec-firewall-bouncer-nftables
# "(legacy)"    → iptables backend → install crowdsec-firewall-bouncer-iptables
```

See [[nftables vs iptables]] for details.
