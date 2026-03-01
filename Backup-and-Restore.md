# Backup and Restore

> ⚠️ **ALPHA SOFTWARE** — This project is experimental and not yet stable for general use. Test in a non-production environment first.


## What to back up

| Data | Location | Contains |
|------|----------|----------|
| CrowdSec database | Docker volume `crowdsec-db` | Bans, alerts, decisions |
| CrowdSec config | Docker volume `crowdsec-config` | Whitelists, custom parsers, local config |
| Bouncer config | `/etc/crowdsec/bouncers/` | API key, bouncer settings |
| acquis.yaml | Repo directory | Log source configuration |

## Backup

### CrowdSec database

```bash
docker exec crowdsec-mailcow sqlite3 /var/lib/crowdsec/data/crowdsec.db ".backup /tmp/crowdsec-backup.db"
docker cp crowdsec-mailcow:/tmp/crowdsec-backup.db ./crowdsec-backup.db
```

### Custom whitelists and parsers

```bash
docker cp crowdsec-mailcow:/etc/crowdsec/parsers/ ./backup-parsers/
```

### Bouncer config

```bash
cp /etc/crowdsec/bouncers/crowdsec-firewall-bouncer.yaml ./bouncer-config-backup.yaml
```

## Restore

### Database

```bash
docker cp ./crowdsec-backup.db crowdsec-mailcow:/tmp/crowdsec-backup.db
docker exec crowdsec-mailcow sqlite3 /var/lib/crowdsec/data/crowdsec.db ".restore /tmp/crowdsec-backup.db"
docker compose restart crowdsec
```

### Whitelists

```bash
docker cp ./backup-parsers/ crowdsec-mailcow:/etc/crowdsec/parsers/
docker compose restart crowdsec
```

## Important

- `docker compose down -v` deletes all Docker volumes including the database and config
- Always back up before running destructive commands
- The bouncer API key is not recoverable — if lost, generate a new one with `cscli bouncers add`
