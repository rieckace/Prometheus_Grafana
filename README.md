# Prometheus + Grafana (Docker Compose)

A minimal, ready-to-run Prometheus and Grafana stack using Docker Compose.

This repository contains a small example setup to collect metrics with Prometheus
and visualize them with Grafana. It also shows how to provision Grafana datasources
and dashboards from the `grafana/` directory so dashboards load automatically.

**What's included**
- **`docker-compose.yml`**: Compose file that runs Prometheus and Grafana.
- **`prometheus/`**: Prometheus configuration (`prometheus.yml`).
- **`grafana/datasources/`**: Grafana provisioning files for datasources.
- **`grafana/dashboards/`**: Example Grafana dashboard JSON files.

**Prerequisites**
- Docker (tested with Docker Engine)
- Docker Compose (or the Compose V2 plugin: `docker compose`)

Quick start
-----------

1. Start the stack:

```bash
docker compose up -d
```

2. Check service status:

```bash
docker compose ps
docker compose logs -f
```

3. Open the UIs in your browser:
- Prometheus: `http://localhost:9090` (check `docker-compose.yml` for host/port)
- Grafana: `http://localhost:3000`

Note: Grafana's default username/password is often `admin`/`admin` unless overridden
in `docker-compose.yml`. Check that file for any custom credentials or environment
variables.

Configuration & customisation
-----------------------------

- Prometheus config file: `prometheus/prometheus.yml` — add or edit `scrape_configs` to collect metrics from additional targets (exporters, apps).
- Grafana provisioning: files under `grafana/datasources/` and `grafana/dashboards/` are used to automatically provision datasources and dashboards on startup. Drop your dashboard JSONs into `grafana/dashboards/` and update provisioning YAMLs if necessary.
- Volumes and persistence: persistent volumes (if defined) are controlled by `docker-compose.yml`. Data and dashboards can be persisted between container restarts.

How to add an exporter or app
----------------------------
1. Add your target's scrape configuration to `prometheus/prometheus.yml` under `scrape_configs`.
2. Reload Prometheus configuration by restarting the Prometheus service:

```bash
docker compose restart prometheus
```

Or run a full stack restart if you changed provisioning for Grafana:

```bash
docker compose down
docker compose up -d
```

Useful commands
---------------

```bash
# Start in background
docker compose up -d

# View logs
docker compose logs -f prometheus
docker compose logs -f grafana

# Restart a single service
docker compose restart prometheus

# Stop and remove containers, networks, volumes
docker compose down -v
```

Troubleshooting
---------------
- If dashboards are missing in Grafana, confirm the provisioning YAML files in `grafana/datasources/` and `grafana/dashboards/` reference the correct paths and that file permissions allow Grafana to read them.
- If Prometheus isn't scraping targets, use the Prometheus UI (`/targets`) to inspect target status and the service logs to diagnose errors.

Next steps / enhancements
------------------------
- Add exporters (node_exporter, cAdvisor, blackbox_exporter) to monitor hosts and containers.
- Configure alerting rules in Prometheus and connect Alertmanager.
- Add role-based access, secure Grafana with TLS and reverse proxy if exposing externally.

License & credits
-----------------
This repository is a small example. Adapt it for your environment and security requirements.

If you'd like, I can also:
- add example exporters and updated `docker-compose.yml` entries
- add a sample dashboard JSON for common Linux metrics

Enjoy monitoring!
