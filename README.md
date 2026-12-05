# My home Gateway setup

The setup is based on [Traefik](https://traefik.io/traefik/)

## Features

- 🔐 Automatically generates TLS certificates using [LetsEncrypt](https://letsencrypt.org/) 🔐
- 🪄 Automatically adds labeled docker containers🪄

## How to use

### Configuration

```bash
# The domain for the traefik dashboard
DOMAIN=traefik.domain.com
# Read Basic http auth section for details
HASHED_ADMIN_USER_PASS=username:password
# Email for LetsEncrypt
LE_EMAIL=yourletsencrypt@email.com
```

### Shared network

In order to route traffic, the gateway must be in the same docker network as the target services.

For this I use external network:

```bash
docker network create mynetwork
```

Then add the network to the gateway service with the following configuration:

```yaml
services:
  traefik:
    ...
    networks:
      - mynetwork


networks:
  mynetwork:
    external: true
```

### Docker labels

```yaml
...
services:
  <service name>:
    ...
    labels:
      - traefik.enable=true

      - traefik.http.middlewares.frontend.basicAuth.users=${HASHED_ADMIN_USER_PASS}
      - traefik.http.routers.<service name>.tls=true
      - traefik.http.routers.<service name>.tls.certresolver=le
      - traefik.http.routers.<service name>.tls.domains[0].main=${DOMAIN}
      - traefik.http.routers.<service name>.rule=Host(`${DOMAIN}`)
      - traefik.http.routers.<service name>.service=<service name>
      - traefik.http.services.<service name>loadbalancer.server.port=5080
      - traefik.http.routers.<service name>.middlewares=frontend
```

### Basic http auth

Generate `HASHED_ADMIN_USER_PASS` using below command

```bash
htpasswd -B -C 10 -c .htpasswd user1
cat .htpasswd | sed -e s/\\$/\\$\\$/g
```

### Example

With this you can expose Treafik dashboard with basic auth on a subdomain

```yaml
labels:
  - traefik.enable=true
  - traefik.http.routers.traefik.rule=Host(`sub.${DOMAIN}`)
  - traefik.http.routers.traefik.tls=true
  - traefik.http.routers.traefik.tls.certresolver=le
  - traefik.http.routers.traefik.service=api@internal
  - traefik.http.services.api.loadbalancer.server.port=8080
  - traefik.http.routers.traefik.tls.domains[0].main=sub.${DOMAIN}
  - traefik.http.routers.traefik.middlewares=frontend
  - traefik.http.middlewares.frontend.basicAuth.users=${HASHED_ADMIN_USER_PASS}
```

## Monitoring

The monitoring core runs in this compose project (`gateway`), from [`monitoring/`](monitoring/). It publishes no ports.

| service | purpose | mem limit |
|---|---|---|
| `victoriametrics` | metrics store ([`scrape.yml`](monitoring/victoriametrics/scrape.yml)), 1y retention | 512m |
| `node-exporter` | host metrics | 64m |
| `telegraf` | per-container metrics ([`telegraf.conf`](monitoring/telegraf/telegraf.conf)) | 128m |
| `grafana` | [dashboards](monitoring/grafana/dashboards/) + [alerting](monitoring/grafana/provisioning/) | 1g |

- `https://grafana.ms.${DOMAIN}`: Pocket ID OIDC login, no local admin.
- Start or update only these four: `docker compose up -d victoriametrics node-exporter telegraf grafana`.
- The network `monitoring` is created once, by hand: `docker network create --internal --subnet 172.30.0.0/24 --gateway 172.30.0.1 monitoring`. Inside `victoriametrics`, `host.docker.internal` is `172.30.0.1`, this host.
- State lives under `${CONFIG_PATH}/monitoring` (`/volume2/monitoring`, owner uid 1000): `victoriametrics/` (the metrics), `grafana/` (Grafana's database: login, alert history), plus the drop-in directories below.
- `.env` needs five keys for Grafana: `TELEGRAM_BOT_TOKEN`, `TELEGRAM_CHAT_ID`, `GF_AUTH_GENERIC_OAUTH_CLIENT_ID`, `GF_AUTH_GENERIC_OAUTH_CLIENT_SECRET`, `GRAFANAREADER_PASSWORD`. Keep `.env` at mode 600.

### Add a stack

A stack adds its scrape jobs and pages by copying files into the drop-in directory `${CONFIG_PATH}/monitoring` (a stack calls it `MONITORING_DIR`), usually with a one-shot compose service `monitoring-install`:

```
victoriametrics/  grafana/          core only: the data
scrape.d/<stack>.yml                a YAML list of scrape configs; job names unique across stacks
scrape.d/<stack>.<name>.token       a secret, placed by hand, mode 600
dashboards/<stack>/*.json           one Grafana folder per stack; tag `monitoring` = a button on `Server overview`
```

VictoriaMetrics reads `scrape.d` at `/etc/victoriametrics/scrape.d` and reloads every 30 s. Grafana reads `dashboards` at `/etc/grafana/stack-dashboards` and reloads every 10 s. A stack's containers that are scraped join the network `monitoring`. `Server overview` is not edited for a new stack.

### Alerts

Rules in [`alerting.yml`](monitoring/grafana/provisioning/alerting/alerting.yml), sent to Telegram.

| alert | fires when |
|---|---|
| `HostMemoryLow` | MemAvailable < 25% of RAM for 10m |
| `HostCpuSaturated` | CPU PSI > 0.5 for 15m |
| `ContainerCrashLoop` | a container restarted 3+ times in 15m |
| `ContainerNotRunning` | a compose container (not `streamystats-nextjs`, not a `monitoring-install`) exited/dead/restarting/created for 5m |
| `ContainerUnhealthy` | healthcheck unhealthy for 5m |
| `ContainerMissing` | a container name (not `streamystats-nextjs`, not a `monitoring-install`) seen in a compose project in the last day is gone for 5m; moving to another compose project does not count |
| `DiskSpaceLow` | `/`, `/volume1` or `/volume2` < 20% free for 15m |
| `ScrapeTargetDown` | a scrape target down for 3m |
| `QbittorrentDown` | qBittorrent WebUI API not answering for 5m |
| `MonitoringInstallFailed` | a stack's `monitoring-install` exited non-zero for 1m |
| `ScrapeConfigBroken` | VictoriaMetrics rejected a file in `scrape.d` for 2m and keeps the previous configuration |

Tuning: edit `alerting.yml`, then `docker restart grafana`.

## DDNS

For DDNS I use [this](https://github.com/8tomat8/ddns)

```yaml
version: "3.9"

include:
  - path: ../ddns/docker-compose.yml

services: ...
```
