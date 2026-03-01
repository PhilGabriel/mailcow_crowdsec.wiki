# Whitelist Setup

> ⚠️ **ALPHA SOFTWARE** — This project is experimental and not yet stable for general use. Test in a non-production environment first.


Whitelisting prevents trusted IPs from being banned. This is important for:

- Your own public IP (SSH, admin access)
- Monitoring systems (Uptime Kuma, etc.)
- Internal networks
- Partner services

## Create a whitelist

```bash
docker exec crowdsec-mailcow bash -c 'cat > /etc/crowdsec/parsers/s02-enrich/my-whitelist.yaml << EOF
name: local/my-whitelist
description: "Whitelist trusted IPs"
whitelist:
  reason: "trusted network"
  ip:
    - "YOUR_PUBLIC_IP"
    - "MONITORING_IP"
  cidr:
    - "10.0.0.0/8"
    - "172.16.0.0/12"
    - "192.168.0.0/16"
EOF'
```

Restart CrowdSec:

```bash
docker compose restart crowdsec
```

## Verify

```bash
docker exec crowdsec-mailcow cscli metrics | grep whitelisted
```

Whitelisted IPs appear in metrics as "Lines whitelisted" but never trigger a ban.

## View current whitelist

```bash
./crowdsec.sh whitelist
```

## Important notes

- The whitelist is stored in the `crowdsec-config` Docker volume
- A `docker compose down -v` will **delete** the whitelist along with all CrowdSec config
- Always [[Backup and Restore]] before destructive operations
- Private RFC1918 ranges (10.x, 172.16.x, 192.168.x) are whitelisted by default in most CrowdSec scenarios, but adding them explicitly is safer
