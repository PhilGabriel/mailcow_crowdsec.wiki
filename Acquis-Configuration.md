# Acquis Configuration

> ⚠️ **ALPHA SOFTWARE** — This project is experimental and not yet stable for general use. Test in a non-production environment first.


The `acquis.yaml` file tells CrowdSec which log sources to monitor. It's mounted into the container as `/etc/crowdsec/acquis.yaml`.

## Default configuration

The included `acquis.yaml` monitors:

| Source | Type | Parser | Status |
|--------|------|--------|--------|
| Nginx (webmail/admin) | Docker | `crowdsecurity/nginx` | ✅ Fully parsed |
| Dovecot (IMAP/POP3) | Docker | `crowdsecurity/dovecot` | ✅ Fully parsed |
| Postfix (SMTP) | Docker | `crowdsecurity/postfix` | ✅ Fully parsed |
| Rspamd (spam filter) | Docker | — | ⚠️ No official parser |
| SOGo (webmail) | Docker | — | ⚠️ No official parser |
| SSH auth logs | File | `crowdsecurity/sshd` | ✅ Fully parsed |

## Adjusting container names

If your Mailcow uses non-default container names, update `acquis.yaml`:

```bash
# Check your actual names
docker ps --format '{{.Names}}' | grep mailcow
```

Then edit `acquis.yaml` accordingly:

```yaml
source: docker
container_name:
  - your-actual-postfix-container-name   # ← change this
labels:
  type: postfix
```

After any change:

```bash
docker compose restart crowdsec
```

## Adding more log sources

To monitor additional containers, add a new YAML document to `acquis.yaml`:

```yaml
---
source: docker
container_name:
  - my-other-container
labels:
  type: nginx    # must match an installed parser
```

Available parser types depend on your installed collections. Check with:

```bash
docker exec crowdsec-mailcow cscli parsers list
```

## About Rspamd and SOGo

These services are included in `acquis.yaml` for completeness but will show as 100% unparsed in metrics. There are no official CrowdSec parsers for them yet. This does not affect the protection of other services.
