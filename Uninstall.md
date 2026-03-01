# Uninstall

> ⚠️ **ALPHA SOFTWARE** — This project is experimental and not yet stable for general use. Test in a non-production environment first.


To completely remove CrowdSec and return to Mailcow's built-in fail2ban.

## Step 1 — Stop and remove the firewall bouncer

```bash
systemctl stop crowdsec-firewall-bouncer
systemctl disable crowdsec-firewall-bouncer
apt remove crowdsec-firewall-bouncer-iptables  # or -nftables
```

## Step 2 — Stop and remove the CrowdSec container

```bash
cd mailcow_crowdsec
docker compose down
```

## Step 3 — Remove Docker volumes

This deletes all CrowdSec data (bans, alerts, config, whitelists):

```bash
docker volume rm mailcow_crowdsec_crowdsec-db mailcow_crowdsec_crowdsec-config
```

## Step 4 — Verify cleanup

```bash
# No CrowdSec iptables rules
iptables -L INPUT -n | grep -i crowdsec
# → should return nothing

# No CrowdSec containers
docker ps | grep crowdsec
# → should return nothing
```

## Step 5 — Re-enable Mailcow fail2ban

```bash
# In /opt/mailcow-dockerized/mailcow.conf:
SKIP_FAIL2BAN=n

# Apply:
cd /opt/mailcow-dockerized
docker compose down
docker compose up -d
```

Verify:

```bash
docker ps | grep fail2ban
# → should show the fail2ban container running
```
