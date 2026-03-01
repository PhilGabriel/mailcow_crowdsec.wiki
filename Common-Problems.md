# Common Problems

> ⚠️ **ALPHA SOFTWARE** — This project is experimental and not yet stable for general use. Test in a non-production environment first.


For the full troubleshooting guide, see [TROUBLESHOOTING.md](https://github.com/PhilGabriel/mailcow_crowdsec/blob/main/TROUBLESHOOTING.md) in the repository.

## Quick reference

| Problem | Likely cause | Quick fix |
|---------|-------------|-----------|
| Container won't start | Wrong network name | `docker network ls \| grep mailcow` and update `docker-compose.yml` |
| No logs being read | Wrong container names | `docker ps --format '{{.Names}}'` and update `acquis.yaml` |
| Bouncer not connecting | Wrong API key | Regenerate with `cscli bouncers add` |
| No bans created | No attacks detected yet | Normal — check `./crowdsec.sh alerts` |
| Rspamd/SOGo unparsed | No official parser | Expected — doesn't affect other services |
| Locked out | Own IP banned | See [[Lockout Recovery]] |
| iptables rules missing | Wrong firewall backend | See [[nftables vs iptables]] |
| High CPU | Large log catch-up or active attack | Check `./crowdsec.sh alerts` |
