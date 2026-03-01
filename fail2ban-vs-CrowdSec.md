# fail2ban vs CrowdSec

> ⚠️ **ALPHA SOFTWARE** — This project is experimental and not yet stable for general use. Test in a non-production environment first.


## Comparison

| | fail2ban | CrowdSec |
|---|---|---|
| **Detection** | Local log analysis only | Local analysis + shared community intelligence |
| **Blocklist** | Only IPs that attacked *your* server | Millions of known-bad IPs from the CrowdSec network |
| **Performance** | Single-threaded, regex-heavy | Go-based, multi-threaded, compiled parsers |
| **Blocking** | iptables rules per IP | ipset/nftables sets — efficient with thousands of IPs |
| **Dashboard** | CLI only | Optional web dashboard via [app.crowdsec.net](https://app.crowdsec.net) |
| **Ecosystem** | Regex jails, manually maintained | Hub with community-maintained parsers, scenarios, collections |
| **Collaborative** | No | Yes — detected attackers are shared with the community |
| **API** | No | REST API (LAPI) for automation and integration |
| **Language** | Python | Go |
| **Config format** | INI-style jail configs | YAML |
| **Docker support** | Limited (needs log file mounts) | Native (reads via Docker socket) |

## When to stay with fail2ban

- You have a working fail2ban setup and no issues
- You prefer the simplicity of regex jails
- You don't want to install a host package (the bouncer)
- Your Mailcow setup is heavily customized with non-standard log formats

## When to switch to CrowdSec

- You want proactive protection (community blocklist blocks known attackers before they try)
- You're tired of fail2ban performance issues on busy servers
- You want a web dashboard for monitoring
- You want to contribute to collaborative security
- You run multiple services and want a single detection engine

## Migration path

The migration is clean and reversible:

1. Disable fail2ban (`SKIP_FAIL2BAN=y` in `mailcow.conf`)
2. Install CrowdSec (see [[Installation]])
3. If anything goes wrong → [[Uninstall]] and re-enable fail2ban

Both tools can technically run simultaneously, but this is not recommended as they may create conflicting iptables rules.
