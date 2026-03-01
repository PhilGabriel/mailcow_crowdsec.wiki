# CrowdSec Central API

> ⚠️ **ALPHA SOFTWARE** — This project is experimental and not yet stable for general use. Test in a non-production environment first.


Enrolling with the CrowdSec Central API gives you access to a web dashboard at [app.crowdsec.net](https://app.crowdsec.net).

## What you get

- Real-time alert feed in the browser
- Ban history and statistics
- Remote management of your instance
- Visualization of attack patterns
- Console-based scenario management

## Setup

**1.** Register at [app.crowdsec.net](https://app.crowdsec.net) (free)

**2.** Go to **Security Engines → Add** and copy your enrollment key

**3.** Add to `.env`:

```
CROWDSEC_ENROLL_KEY=your_enrollment_key_here
CROWDSEC_INSTANCE_NAME=my-mailcow-server
```

**4.** Uncomment in `docker-compose.yml`:

```yaml
environment:
  ENROLL_KEY: "${CROWDSEC_ENROLL_KEY}"
  ENROLL_INSTANCE_NAME: "${CROWDSEC_INSTANCE_NAME}"
```

**5.** Restart:

```bash
docker compose restart crowdsec
```

**6.** Accept the enrollment in the dashboard

## Verify enrollment

```bash
docker exec crowdsec-mailcow cscli capi status
```

## Note

Enrollment is entirely optional. CrowdSec works fully without it — you still receive the community blocklist. The dashboard just adds visibility and remote management.
