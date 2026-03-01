# Helper Script

> ⚠️ **ALPHA SOFTWARE** — This project is experimental and not yet stable for general use. Test in a non-production environment first.


`crowdsec.sh` provides shortcuts for common CrowdSec operations.

## Usage

```bash
./crowdsec.sh <command>
```

## Commands

| Command | Description |
|---------|-------------|
| `status` | Full overview: container, bouncer, bans, metrics |
| `bans` | List all active bans |
| `alerts` | Show last 20 alerts |
| `metrics` | Full CrowdSec metrics output |
| `unban <IP>` | Remove a ban for a specific IP |
| `whitelist` | Show custom whitelist files and their contents |
| `update` | Update CrowdSec hub (parsers, scenarios, collections) |
| `logs` | Follow CrowdSec container logs in real time (Ctrl+C to stop) |
| `health` | Check LAPI, CAPI, bouncer service, and iptables rules |

## Examples

```bash
# Check if everything is running
./crowdsec.sh health

# Someone locked out? Unban them
./crowdsec.sh unban 203.0.113.42

# Update detection rules
./crowdsec.sh update

# Watch logs for debugging
./crowdsec.sh logs
```

## Requirements

- Must be run from the repo directory (uses `docker compose`)
- Requires `docker` and `systemctl` to be available
- Run as root or with sudo
