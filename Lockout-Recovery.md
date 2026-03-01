# Lockout Recovery

> ⚠️ **ALPHA SOFTWARE** — This project is experimental and not yet stable for general use. Test in a non-production environment first.


If you accidentally banned your own IP and can no longer reach the server.

## Via KVM/Console access

Most hosting providers offer a KVM console or rescue system that bypasses network restrictions.

### Option 1: Remove the ban

```bash
docker exec crowdsec-mailcow cscli decisions delete --ip YOUR_IP
```

### Option 2: Stop the bouncer temporarily

```bash
# Stop bouncer → iptables rules are cleared
systemctl stop crowdsec-firewall-bouncer

# Remove the ban
docker exec crowdsec-mailcow cscli decisions delete --ip YOUR_IP

# Restart bouncer
systemctl start crowdsec-firewall-bouncer
```

### Option 3: Nuclear option

```bash
# Flush all CrowdSec iptables rules
iptables -F CROWDSEC_CHAIN 2>/dev/null
iptables -F crowdsec-blacklists 2>/dev/null

# Restart bouncer (re-creates rules from current decisions)
systemctl restart crowdsec-firewall-bouncer
```

## Prevention

Set up a whitelist for your IPs **before** you need it:

→ [[Whitelist Setup]]

## If you have no console access

Contact your hosting provider and ask them to:
1. Provide temporary KVM/console access, or
2. Run `systemctl stop crowdsec-firewall-bouncer` on your server

Once you have access again, immediately set up a whitelist.
