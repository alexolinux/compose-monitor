# compose-monitor

-----------------

A lightweight monitoring and container management stack for Raspberry Pi hosts using Docker Compose, Prometheus, Grafana, node-exporter, and Portainer.

This project monitors multiple Linux hosts in the same local network, with a Grafana dashboard ready for primary system metrics such as CPU, memory, network usage, disk, load average, and uptime, plus Portainer Agent support to manage remote Docker hosts from the main cluster.

## Overview

The main monitoring stack (`docker-compose.yml`) includes:

- **Prometheus** for metric scraping
- **node-exporter** for local host metrics (`node1`)
- **Grafana** for visualization
- **Portainer CE** for container and multi-host management

The remote agent stack (`docker-compose.agent.yml`) includes:

- **Portainer Agent** (`portainer/agent`) on port `9001` for remote container control from the main Portainer instance
- **node-exporter** (`prom/node-exporter`) on port `9100` for Prometheus host metrics

The default setup is prepared to monitor at least two Raspberry hosts: `node1` (main monitoring host) and `node2` (remote host).

## Requirements

- Raspberry Pi or any Linux host with Docker and Docker Compose
- Docker Engine
- Docker Compose v2
- Network access between the monitoring host and remote agent hosts (ports `9001` and `9100`)
- Optional: local DNS or static private IPs in the network

## Project structure

- `docker-compose.yml` — main monitoring stack (`portainer`, `node-exporter`, `prometheus`, `grafana`)
- `docker-compose.agent.yml` — remote node agent stack (`portainer-agent`, `node-exporter`)
- `.env.example` — template for local environment variables
- `prometheus.yml` — default Prometheus config scraping `prometheus:9090`, `node-exporter:9100` (`node1`), and `node2.local:9100` (`node2`)
- `grafana/provisioning/datasources/datasource.yml` — Grafana Prometheus datasource config
- `grafana/provisioning/dashboards/dashboard.yml` — dashboard auto-provisioning
- `grafana/provisioning/dashboards/raspberry-system-overview.json` — pre-built system overview dashboard
- Optional local files (ignored by `.gitignore`): `.env`, `docker-compose.override.yml`, `prometheus.local.yml`

## Dashboard included

The project ships with a Grafana dashboard named:

- `Raspberry Pi System Overview`

It includes:

- CPU usage
- Memory usage
- Swap usage
- Network throughput
- Disk usage
- Load average
- Uptime
- Host selector (`instance`) for `node1` and `node2`

## Quick start (Main monitoring host)

1. Clone the repository on the main monitoring host (`node1`):

   ```shell
   git clone <your-repo-url>
   cd compose-monitor
   ```

2. Create `.env` from `.env.example` and adjust the values:

   ```shell
   cp .env.example .env
   vim .env
   ```

   Example values:

   ```dotenv
   GRAFANA_USERNAME=admin
   GRAFANA_PASSWORD=change-me
   GRAFANA_PORT=3000
   PORTAINER_VERSION=latest
   DATASOURCE1=192.168.1.75
   DATASOURCE2=192.168.1.80
   # Optional: override default extra_hosts names (node1.local / node2.local)
   # DATASOURCE1_HOST=node1.local
   # DATASOURCE2_HOST=node2.local
   # Optional: point Prometheus to a local config file (ignored by git)
   # PROMETHEUS_CONFIG=./prometheus.local.yml
   ```

   - `GRAFANA_PORT` sets both the published host port and `GF_SERVER_ROOT_URL` (defaults to `3000`).
   - `PORTAINER_VERSION` is optional and defaults to `latest`.
   - `DATASOURCE1` and `DATASOURCE2` are mapped in Prometheus `extra_hosts` as `${DATASOURCE1_HOST:-node1.local}` and `${DATASOURCE2_HOST:-node2.local}`.
   - `PROMETHEUS_CONFIG` is optional and defaults to `./prometheus.yml`.

3. Review `prometheus.yml` (or use `prometheus.local.yml` with a local `docker-compose.override.yml` if you want custom targets outside git):

   ```yaml
   global:
     scrape_interval: 1m

   scrape_configs:
     - job_name: 'prometheus'
       scrape_interval: 1m
       static_configs:
         - targets: ['prometheus:9090']

     - job_name: 'node1'
       static_configs:
         - targets: ['node-exporter:9100']
           labels:
             instance: node1

     - job_name: 'node2'
       static_configs:
         - targets: ['node2.local:9100']
           labels:
             instance: node2
   ```

   > Note: To keep your Raspberry hostnames and targets untouched across git pulls, copy your config to `prometheus.local.yml` (ignored by `.gitignore`) and set `PROMETHEUS_CONFIG=./prometheus.local.yml` plus `DATASOURCE1_HOST` / `DATASOURCE2_HOST` in `.env`.

4. Start the monitoring stack:

   ```shell
   docker compose up -d
   ```

5. Check the services:

   ```shell
   docker compose ps
   ```

## Accessing the services

After startup:

- Prometheus: `http://<monitoring-host>:9090`
- Grafana: `http://<monitoring-host>:<GRAFANA_PORT>` (e.g. `3000`)
- Portainer: `http://<monitoring-host>:9000`

Grafana credentials are configured in `.env` (`GRAFANA_USERNAME` and `GRAFANA_PASSWORD`, both defaulting to `admin` if unset).

## Configure monitored remote hosts (Agents)

Each remote host (such as `node2`) can run both **Portainer Agent** and **node-exporter** using `docker-compose.agent.yml` so the main cluster can both scrape its metrics and manage its Docker containers.

1. On the remote host, clone the repository (or copy `docker-compose.agent.yml`):

   ```shell
   git clone <your-repo-url>
   cd compose-monitor
   ```

2. Start the agent stack:

   ```shell
   docker compose -f docker-compose.agent.yml up -d
   ```

   This exposes:
   - `portainer-agent` on port `9001`
   - `node-exporter` on port `9100`

   *(Optional)* Set `PORTAINER_VERSION` in `.env` or inline (`PORTAINER_VERSION=2.27.1 docker compose -f docker-compose.agent.yml up -d`) to pin the Portainer Agent version to match your main Portainer server.

3. Verify the `node-exporter` metrics endpoint:

   ```shell
   curl http://<agent-host-ip>:9100/metrics
   ```

4. Register the remote host in Portainer:
   1. Open Portainer at `http://<monitoring-host>:9000`
   2. Go to **Environments** → **Add environment**
   3. Select **Docker Standalone** → **Agent**
   4. Enter a **Name** (e.g. `node2`) and **Environment address**: `<agent-host-ip>:9001`
   5. Click **Connect**

## Grafana dashboard usage

Once the stack is running:

1. Open Grafana at `http://<monitoring-host>:<GRAFANA_PORT>`
2. Log in with the configured credentials
3. Open the dashboard `Raspberry Pi System Overview`
4. Use the `instance` selector to view:
   - `All`
   - `node1`
   - `node2`

The dashboard is designed to work with both hosts at the same time, comparing health and usage in real time.

## Security note

This project intentionally keeps private IP addresses and credentials out of the main repository. Store real values in `.env`, `docker-compose.override.yml`, and `prometheus.local.yml`, which are excluded by `.gitignore`.

## Useful commands

```shell
# View logs (main stack)
docker compose logs -f prometheus
docker compose logs -f grafana

# Restart or stop the main stack
docker compose restart
docker compose down

# Manage the remote agent stack
docker compose -f docker-compose.agent.yml ps
docker compose -f docker-compose.agent.yml logs -f
docker compose -f docker-compose.agent.yml down
```

## Troubleshooting

### Prometheus is not scraping targets

- Confirm the monitored hosts are reachable from the monitoring host.
- Verify that `node-exporter` is listening on port `9100` on each host.
- Check targets in Prometheus at `http://<monitoring-host>:9090/targets`.
- Confirm `node2.local` (or your `DATASOURCE2_HOST`) is configured in `.env` so Prometheus resolves `DATASOURCE2` via `extra_hosts`.

### Portainer Agent cannot connect

- Confirm `portainer-agent` is running on the remote host (`docker compose -f docker-compose.agent.yml ps`).
- Verify port `9001` is reachable from the main monitoring host and not blocked by a firewall.
- Ensure the `portainer/agent` version is compatible with `portainer/portainer-ce` (`PORTAINER_VERSION`).

### Grafana is not loading

- Verify the containers are running (`docker compose ps`) and `GRAFANA_PORT` is set in `.env`.
- Check the logs:

  ```shell
  docker compose logs -f grafana
  ```

### Port conflict

A service may already be using the configured port (`8000`, `9000`, `9001`, `9090`, `9100`, or `GRAFANA_PORT`). Adjust the host ports in `docker-compose.yml` or `docker-compose.agent.yml` if necessary.

## Notes

- This project is intended for a private LAN or local monitoring scenario.
- It is a practical monitoring and container-management setup for Raspberry Pi hosts and similar Linux devices.
- The dashboard is optimized for primary operational metrics rather than deep application tracing.
