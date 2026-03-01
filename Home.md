# CrowdSec for Mailcow

> ⚠️ **ALPHA SOFTWARE** — This project is experimental and not yet stable for general use. Test in a non-production environment first.


Welcome to the **CrowdSec for Mailcow** wiki — a drop-in replacement for Mailcow's built-in fail2ban.

---

## 📖 Pages

### Getting Started
- [[Installation]] — Full step-by-step setup guide
- [[Quick Start]] — TL;DR for experienced users
- [[Requirements]] — What you need before installing

### Configuration
- [[Acquis Configuration]] — Log sources and container names
- [[Whitelist Setup]] — Protect your IPs from being banned
- [[CrowdSec Central API]] — Optional web dashboard enrollment
- [[nftables vs iptables]] — Choosing the right firewall backend

### Operations
- [[Helper Script]] — `crowdsec.sh` command reference
- [[Updating]] — Keep CrowdSec and hub components current
- [[Backup and Restore]] — Protect your CrowdSec data
- [[Uninstall]] — Remove CrowdSec and return to fail2ban

### Troubleshooting
- [[Common Problems]] — Frequently encountered issues and fixes
- [[Lockout Recovery]] — What to do if you ban yourself

### Background
- [[Architecture]] — How CrowdSec works with Mailcow
- [[fail2ban vs CrowdSec]] — Why switch?
