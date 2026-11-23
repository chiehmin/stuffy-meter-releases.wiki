# Prometheus & Grafana Monitoring Stack

> **Languages:** **English** | [[繁體中文|Prometheus-and-Grafana-zh-Hant]]

Run your own self-hosted **Prometheus + Grafana** stack on any machine with Docker (Linux server, Raspberry Pi, mini PC, Synology NAS, macOS, or Windows) to record **5 years of multi-room air-quality history**, view pre-built dashboards, log power cuts on Battery edition monitors, and receive custom alerts.

## Contents

- [What Is Included](#what-is-included)
- [Step 1: Download & Extract the Stack](#step-1-download--extract-the-stack)
- [Step 2: Initialize & Start with Docker](#step-2-initialize--start-with-docker)
- [Step 3: Verify Prometheus Targets](#step-3-verify-prometheus-targets)
- [Step 4: Open Grafana](#step-4-open-grafana)
- [Naming Rooms & Manual IPs](#naming-rooms--manual-ips-docker-desktop--static-targets)
- [Alerts & Everyday Commands](#alerts--everyday-commands)

## What Is Included

- **Air quality dashboard** (Grafana home page): live CO₂, air-quality level, temperature, humidity, and VOC index across all rooms, 24 h / 7 d trends, time with good air, daily average CO₂, dew point, and absolute humidity.
- **Monitors & Power dashboard:** per-monitor online status, firmware & board revision, USB/battery source timeline, power-cut log, battery charge & voltage, Wi-Fi signal, free memory, uptime, restarts, and sensor errors.
- **Automatic mDNS discovery:** on Linux / Raspberry Pi / NAS hosts, new Stuffy Meters on the same LAN are discovered automatically (`_stuffymeter._tcp`).
- **6 pre-provisioned Grafana alert rules:** monitor offline, bad CO₂ for 10 minutes, sensor error, repeated restarts, running on battery, and low battery.

![Grafana Air quality dashboard showing five rooms](img/home.png)

## Step 1: Download & Extract the Stack

Download **`stuffy_meter_monitoring_v2.0.1.tar.gz`** from the [Latest Release](https://github.com/chiehmin/stuffy-meter-releases/releases/latest) (it contains `docker-compose.yml`, `.env.example`, `prometheus/prometheus.yml`, pre-provisioned Grafana dashboards and alert rules, mDNS discovery, and `stack.sh`):

```sh
tar -xzf stuffy_meter_monitoring_v2.0.1.tar.gz
cd stuffy-meter-monitoring
```

## Step 2: Initialize & Start with Docker

Requires Docker with the Compose plugin (`docker compose`).

**Recommended on Linux / Raspberry Pi / NAS / macOS (`stack.sh` — automatically generates a random Grafana password and picks free ports):**

```sh
bash stack.sh init
bash stack.sh up
```

`stack.sh init` prints the generated Grafana `admin` password once (run `bash stack.sh password` anytime to view it again).

**Windows PowerShell or plain `docker compose` (no `bash` needed):**

```sh
cp .env.example .env       # edit .env and set GRAFANA_ADMIN_PASSWORD
mkdir -p data/prometheus data/grafana
docker compose up -d
```

## Step 3: Verify Prometheus Targets

Within a minute, open **`http://<host>:9090/targets`** (replace `<host>` with your Docker host's IP or `localhost`). Every monitor on your LAN should show **`UP`** under the `stuffymeter` scrape pool:

![Prometheus targets page showing Stuffy Meter monitors UP](img/prometheus-targets.png)

## Step 4: Open Grafana

Open **`http://<host>:3000`** in your browser and sign in as **`admin`** with the password from Step 2. The **Air quality** dashboard opens automatically as the home page; switch to **Stuffy Meter · Monitors** at the top to view device health, power cuts, and battery telemetry:

![Grafana Monitors and Power dashboard](img/devices.png)

## Naming Rooms & Manual IPs (Docker Desktop / Static Targets)

- **Give discovered monitors room names:** edit `targets/rooms.yml` with one line per monitor (`<device_id>: Living Room` — find the 6-character ID on the monitor's Device Info screen or hostname `stuffymeter-<id>`), then apply without restarting containers:
  ```sh
  bash stack.sh reload
  ```
- **Docker Desktop (macOS / Windows) or static IPs:** mDNS multicast does not cross Docker Desktop's VM network, so list your monitors' IP addresses in `targets/static.yml` instead (Prometheus automatically re-reads `targets/` every few seconds, or run `bash stack.sh reload`):
  ```yaml
  - targets: ["192.168.1.42:80"]
    labels:
      room: Living Room
      instance: stuffymeter-a1b2c3
  ```

## Alerts & Everyday Commands

- **Alert notifications:** all 6 alert rules are pre-loaded in Grafana under **Alerting → Alert rules**. Add a contact point under **Alerting → Contact points** (Telegram, email, Slack, Discord, ntfy, etc.) to receive notifications.
- **Common commands** (inside `stuffy-meter-monitoring/`):
  - `bash stack.sh status` — check container health, ports, and discovered monitors
  - `bash stack.sh reload` — reload `targets/rooms.yml`, `targets/static.yml`, dashboards, and alert rules with zero downtime
  - `bash stack.sh password` — show the Grafana admin password
  - `bash stack.sh logs [prometheus|grafana|discovery]` — view container logs
  - `bash stack.sh down` — stop containers while keeping all history in `data/`

Want to connect your own existing Prometheus instance directly? See [[Prometheus Metrics|Prometheus-Metrics]] for the raw `/metrics` endpoint and PromQL examples.
