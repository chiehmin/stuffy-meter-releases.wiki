# Stuffy Meter

> **Languages:** **English** | [[繁體中文|Home-zh-Hant]]

Welcome to the **Stuffy Meter** user guide (firmware **v2.0.0**).

## Quickstart — Set Up Your Device

Choose your language to jump directly to the step-by-step setup guide:

- **[[English — Quickstart Guide|Quickstart]]**
- **[[繁體中文 — 快速入門指南|Quickstart-zh-Hant]]**

![Stuffy Meter](img/user_guide/device-photo-en.jpg)

Stuffy Meter is a Wi-Fi air-quality monitor measuring **CO₂, temperature, relative humidity, dew point, absolute humidity, and VOC index**, managed completely through its built-in web dashboard — no extra apps or cloud accounts needed.

> **Find your monitor automatically:** Open **[cmwang.dev/stuffy-meter](https://cmwang.dev/stuffy-meter)** on any phone or computer connected to the same Wi-Fi to automatically discover your Stuffy Meter and open its dashboard.

| Edition | Power | Board |
| --- | --- | --- |
| **USB edition** | USB-C | `3.2` |
| **Battery edition** | USB-C + 18650 backup battery (2–3 days on power cut) | `4.1` |

## User Guides

- **[[Quickstart Guide|Quickstart]]** — Power on, Wi-Fi setup on your phone, web dashboard & app install, recommended settings, calibration, Telegram alerts, Wi-Fi updates, button/LED guide, and troubleshooting.
- **[[Telegram Alerts|Telegram-Alerts]]** — Instant air-quality push notifications and `/status` bot commands.
- **[[Prometheus & Grafana|Prometheus-and-Grafana]]** — Self-hosted Docker Compose stack with 5-year history, pre-built Grafana dashboards, mDNS auto-discovery, and alert rules.

## Smart Home & Integrations

- **[Home Assistant Integration (HACS)](https://github.com/chiehmin/ha-stuffy-meter)** — Easiest way to add Stuffy Meter to Home Assistant: 100% local, automatic mDNS discovery, **no MQTT broker required** (see [[Quickstart|Quickstart#9-home-assistant--smart-home-integrations-optional]]).
- **[[MQTT & Home Assistant|MQTT-and-Home-Assistant]]** — Connect via an existing MQTT broker (**Settings > MQTT**, auto-discovery included).
- **[[REST API|REST-API]]** — Local HTTP JSON API for live readings, 1 h / 24 h / 7 d history, configuration, and automation.
- **[[Prometheus Metrics|Prometheus-Metrics]]** — Local `/metrics` exporter for Prometheus & Grafana dashboards.

## Downloads

Most monitors update automatically over Wi-Fi. Firmware update images (`.bin`), 3D-printable case files (`.stl`), and the Prometheus + Grafana Docker stack (`stuffy_meter_monitoring_v2.0.0.tar.gz`) are published on [GitHub Releases](https://github.com/chiehmin/stuffy-meter-releases/releases/latest).
