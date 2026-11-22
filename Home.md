# Stuffy Meter

Welcome to the **Stuffy Meter** user guide (firmware **v2.0.0**).
歡迎來到 **Stuffy Meter** 空氣品質監測器使用說明（韌體 **v2.0.0**）。

![Stuffy Meter](img/user_guide/device-photo-zh.jpg)

Stuffy Meter is a Wi-Fi air-quality monitor measuring **CO₂, temperature, relative humidity, dew point, absolute humidity, and VOC index**, managed completely through its built-in web dashboard — no extra apps or cloud accounts needed.

> **Find your monitor automatically / 自動尋找裝置：** Open **[cmwang.dev/stuffy-meter](https://cmwang.dev/stuffy-meter)** on any phone or computer connected to the same Wi-Fi to automatically discover your Stuffy Meter and open its dashboard.

| Edition / 版本 | Power / 供電 | Board / 主機板 |
| --- | --- | --- |
| **USB edition / USB 版** | USB-C | `3.2` |
| **Battery edition / 電池版** | USB-C + 18650 backup battery (2–3 days on power cut) | `4.1` |

## Getting Started / 快速開始

- **[[Quickstart (English)|Quickstart]]** — Power on, Wi-Fi setup on your phone, web dashboard & app install, recommended settings, calibration, Telegram alerts, Wi-Fi updates, button/LED guide, and troubleshooting.
- **[[快速入門指南 (繁體中文)|Quickstart-zh-Hant]]** — 開機、手機 Wi-Fi 配網、網頁儀表板與加到主畫面、常用設定（裝置名稱／中文顯示／夜間模式）、溫濕度與 CO₂ 校正、Telegram 推播通知、Wi-Fi 韌體升級、按鍵與燈號說明及故障排解。
- **[[Telegram Alerts (English)|Telegram-Alerts]]** / **[[Telegram 推播設定 (繁體中文)|Telegram-Alerts-zh-Hant]]** — Instant air-quality push notifications and `/status` bot commands.

## Smart Home & Integrations / 智慧家庭與進階整合

- **[Home Assistant Integration (HACS)](https://github.com/chiehmin/ha-stuffy-meter)** — Easiest way to add Stuffy Meter to Home Assistant: 100% local, automatic mDNS discovery, **no MQTT broker required** (免 MQTT、自動探索，見 [[Quickstart|Quickstart#9-home-assistant--smart-home-integrations-optional]] / [[快速入門|Quickstart-zh-Hant#9-整合至-home-assistant-與智慧家庭選用]]).
- **[[MQTT & Home Assistant|MQTT-and-Home-Assistant]]** — Connect via an existing MQTT broker (**Settings > MQTT**, auto-discovery included).
- **[[REST API|REST-API]]** — Local HTTP JSON API for live readings, 1 h / 24 h / 7 d history, configuration, and automation.
- **[[Prometheus Metrics|Prometheus-Metrics]]** — Local `/metrics` exporter for Prometheus & Grafana dashboards.

## Firmware Downloads / 韌體下載

Most monitors update automatically over Wi-Fi. Release notes, update images (`.bin`), and 3D-printable case files (`.stl`) are published on [GitHub Releases](https://github.com/chiehmin/stuffy-meter-releases/releases/latest).
