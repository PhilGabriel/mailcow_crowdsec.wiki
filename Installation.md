# Installation

> ⚠️ **ALPHA SOFTWARE** — This project is experimental and not yet stable for general use. Test in a non-production environment first.


For the full step-by-step installation guide, see [INSTALL.md](https://github.com/PhilGabriel/mailcow_crowdsec/blob/main/INSTALL.md) in the repository.

## Summary

1. **Disable Mailcow fail2ban** → `SKIP_FAIL2BAN=y` in `mailcow.conf`
2. **Clone the repo** → `git clone https://github.com/PhilGabriel/mailcow_crowdsec.git`
3. **Configure** → `cp .env.example .env`
4. **Start CrowdSec** → `docker compose up -d`
5. **Install bouncer** → `apt install crowdsec-firewall-bouncer-iptables`
6. **Generate API key** → `docker exec crowdsec-mailcow cscli bouncers add firewall-bouncer`
7. **Configure bouncer** → paste key into `/etc/crowdsec/bouncers/crowdsec-firewall-bouncer.yaml`
8. **Start bouncer** → `systemctl enable --now crowdsec-firewall-bouncer`
9. **Verify** → `./crowdsec.sh status`

## Next steps

- [[Whitelist Setup]] — protect your IPs
- [[CrowdSec Central API]] — optional dashboard
- [[Helper Script]] — command reference
