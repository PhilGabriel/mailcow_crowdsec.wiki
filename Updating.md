# Updating

> ⚠️ **ALPHA SOFTWARE** — This project is experimental and not yet stable for general use. Test in a non-production environment first.


## Update hub components

CrowdSec parsers, scenarios, and collections are updated regularly by the community:

```bash
docker exec crowdsec-mailcow cscli hub update
docker exec crowdsec-mailcow cscli hub upgrade

# Or use the helper script:
./crowdsec.sh update
```

Consider restarting after major updates:

```bash
docker compose restart crowdsec
```

## Update the CrowdSec Docker image

```bash
docker compose pull
docker compose up -d
```

> **Note:** The `docker-compose.yml` pins to a specific version (e.g., `v1.7.4`). To update, change the version tag in the file, then pull and recreate.

## Update the firewall bouncer

```bash
apt update
apt upgrade crowdsec-firewall-bouncer-iptables
systemctl restart crowdsec-firewall-bouncer
```

## Check for available updates

```bash
# CrowdSec version
docker exec crowdsec-mailcow cscli version

# Hub components with available updates
docker exec crowdsec-mailcow cscli hub list -a | grep "update"

# Bouncer package version
dpkg -l | grep crowdsec-firewall-bouncer
```
