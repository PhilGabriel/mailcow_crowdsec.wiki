# Quick Start

> ⚠️ **ALPHA SOFTWARE** — This project is experimental and not yet stable for general use. Test in a non-production environment first.


For experienced users who know CrowdSec and Docker.

```bash
# Clone
git clone https://github.com/PhilGabriel/mailcow_crowdsec.git
cd mailcow_crowdsec && cp .env.example .env

# Disable Mailcow fail2ban
sed -i 's/SKIP_FAIL2BAN=.*/SKIP_FAIL2BAN=y/' /opt/mailcow-dockerized/mailcow.conf
cd /opt/mailcow-dockerized && docker compose up -d && cd -

# Start CrowdSec
docker compose up -d

# Install + configure bouncer
apt install -y crowdsec-firewall-bouncer-iptables
API_KEY=$(docker exec crowdsec-mailcow cscli bouncers add firewall-bouncer -o raw)
sed -i "s|^api_key:.*|api_key: ${API_KEY}|" /etc/crowdsec/bouncers/crowdsec-firewall-bouncer.yaml
sed -i "s|^api_url:.*|api_url: http://127.0.0.1:8082/|" /etc/crowdsec/bouncers/crowdsec-firewall-bouncer.yaml
systemctl enable --now crowdsec-firewall-bouncer

# Verify
./crowdsec.sh status
```
