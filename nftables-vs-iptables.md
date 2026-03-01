# nftables vs iptables

> ⚠️ **ALPHA SOFTWARE** — This project is experimental and not yet stable for general use. Test in a non-production environment first.


The CrowdSec firewall bouncer supports both **iptables** and **nftables**. You need to install the correct package for your system.

## Check your system

```bash
iptables --version
```

| Output contains | Your system uses | Install package |
|----------------|-----------------|----------------|
| `(nf_tables)` | nftables | `crowdsec-firewall-bouncer-nftables` |
| `(legacy)` | iptables | `crowdsec-firewall-bouncer-iptables` |

## Switching from iptables to nftables

```bash
# Remove iptables bouncer
systemctl stop crowdsec-firewall-bouncer
apt remove crowdsec-firewall-bouncer-iptables

# Install nftables bouncer
apt install crowdsec-firewall-bouncer-nftables

# Re-configure with your API key
nano /etc/crowdsec/bouncers/crowdsec-firewall-bouncer.yaml
# Set: api_url: http://127.0.0.1:8082/
# Set: api_key: <your key>

# Start
systemctl enable --now crowdsec-firewall-bouncer
```

## How to verify

**iptables:**
```bash
iptables -L INPUT -n | grep -i crowdsec
```

**nftables:**
```bash
nft list ruleset | grep crowdsec
```

## Which should I use?

- **iptables** — if it's working and you're familiar with it, keep it
- **nftables** — if your system defaults to it (check with `iptables --version`)
- Don't mix both — use whichever your system uses natively
