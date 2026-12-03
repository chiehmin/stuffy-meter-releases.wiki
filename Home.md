# Stuffy Meter

> **Languages:** **English** | [[繁體中文|首頁]]

Welcome to the **Stuffy Meter** user guide (firmware **v2.5.2**).

## Quickstart — Set Up Your Device

Choose your language to jump directly to the step-by-step setup guide:

- **[[English — Quickstart Guide|Quickstart]]**
- **[[繁體中文 — 快速入門指南|快速入門指南]]**

![Stuffy Meter](img/user_guide/device-photo-en.jpg)

Stuffy Meter is a Wi-Fi air-quality monitor measuring **CO₂, temperature, relative humidity, dew point, absolute humidity, and VOC index**, managed completely through its built-in web dashboard (with **Insights** for ventilation trend, mold & thermal comfort, and 7-day CO₂ stats) — no extra apps or cloud accounts needed.

> **Find your monitor automatically:** Open **[cmwang.dev/stuffy-meter/discovery/](https://cmwang.dev/stuffy-meter/discovery/)** on any phone or computer connected to the same Wi-Fi to automatically discover your Stuffy Meter and open its dashboard.

| Edition | Power | Board |
| --- | --- | --- |
| **USB edition** | USB-C | `3.2` |
| **Battery edition** | USB-C + 18650 backup battery (2–3 days on power cut) | `4.1` |

## User Guides

- **[[Quickstart Guide|Quickstart]]** — Power on, Wi-Fi setup on your phone, web dashboard & app install, recommended settings (3 screen styles, optional ambient background, room name, night mode), calibration, Telegram & HTTP Webhook alerts (LINE, Discord, Slack, ntfy, Shelly/Tasmota/HA), Wi-Fi updates, button/LED guide, and troubleshooting.
- **[[Telegram Alerts|Telegram-Alerts]]** — Instant air-quality push notifications and `/status` bot commands.
- **[[Prometheus & Grafana|Prometheus-and-Grafana]]** — Self-hosted Docker Compose stack (5-year history, pre-built Grafana dashboards, mDNS auto-discovery, alert rules) plus direct `/metrics` scraping & PromQL reference.

## Smart Home & API

- **[Home Assistant Integration (HACS)](https://github.com/chiehmin/ha-stuffy-meter)** — Easiest way to add Stuffy Meter to Home Assistant: 100% local, automatic mDNS discovery, **no MQTT broker required** (see [[Quickstart|Quickstart#9-home-assistant--smart-home-integrations-optional]]).
- **[[MQTT & Home Assistant|MQTT-and-Home-Assistant]]** — Connect via an existing MQTT broker (**Settings > MQTT**, auto-discovery included).
- **[[REST API & Webhooks|REST-API]]** — Local HTTP JSON API for live readings, 1 h / 24 h / 7 d history, outbound HTTP Webhooks (`POST`/`GET` for LINE, Discord, Slack, ntfy, Shelly, Tasmota, HA), and automation.

## Downloads

Most monitors update automatically over Wi-Fi. Need to flash or recover a monitor over USB-C directly from Chrome or Edge? Use the **[USB-C Web Flasher & Provisioning Tool](https://cmwang.dev/stuffy-meter/flash/)**. Firmware update images (`.bin`), 3D-printable enclosures (`stuffy_meter_enclosures.zip` or browse by folder under [`enclosures/`](https://github.com/chiehmin/stuffy-meter-releases/tree/main/enclosures)), the Prometheus + Grafana Docker stack (`stuffy_meter_monitoring_v2.0.4.tar.gz`), and Stuffy Meter brand icons (`stuffy_meter_icon_512.png`, `stuffy_meter_icon.svg`) are published on [GitHub Releases](https://github.com/chiehmin/stuffy-meter-releases/releases/latest).
