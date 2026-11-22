# Stuffy Meter Wiki

Documentation and integration guide for **Stuffy Meter** (firmware **v1.10.0**), an ESP32-C3 air-quality monitor measuring **CO₂, temperature, relative humidity, dew point, absolute humidity, and VOC index** (Sensirion SCD41 + SGP40), available in two hardware editions:

| Edition | Board rev | Power | Firmware image |
| --- | --- | --- | --- |
| **USB edition** | `3.2` | USB-C | `stuffy_meter_fw1.10.0_board3.2.bin` |
| **Battery edition** | `4.1` | USB-C + 18650 Li-ion backup | `stuffy_meter_fw1.10.0_board4.1.bin` |

## Pages

- **[[Quickstart]]** — Power on, Wi-Fi setup, web dashboard, calibration, automatic updates, NAS dashboards, button & LED reference, troubleshooting, and flashing a new board.
- **[[REST API|REST-API]]** — HTTP JSON endpoints (port 80) for readings, 1 h / 24 h / 7 d history, configuration, calibration, OTA updates, and logs, with `curl` examples.
- **[[Prometheus Metrics|Prometheus-Metrics]]** — `/metrics` exporter reference, `prometheus.yml` scrape configuration, and PromQL examples.
- **[[MQTT & Home Assistant|MQTT-and-Home-Assistant]]** — MQTT topics, remote commands, and Home Assistant auto-discovery.
- **[[Telegram & Serial Console|Telegram-and-Console]]** — Telegram air-quality push alerts, `/status` bot command, and USB-C serial console reference.

## Quick Integration Cheat Sheet

Replace `stuffymeter-a1b2c3.local` with your monitor's hostname or IP address (shown on the monitor's *Device info* screen).

```sh
# Current readings and device status (public, no auth)
curl -s http://stuffymeter-a1b2c3.local/api/status | jq .readings

# Last 24 h history at 5-minute resolution, or last 7 days at 30-minute resolution
curl -s "http://stuffymeter-a1b2c3.local/api/history?minutes=1440&step=5"
curl -s "http://stuffymeter-a1b2c3.local/api/history?minutes=10080&step=30"

# Prometheus metrics scrape endpoint (public, no auth)
curl -s http://stuffymeter-a1b2c3.local/metrics

# Update a setting (admin Basic auth + JSON content type required)
curl -u admin:<password> -H 'Content-Type: application/json' \
     -d '{"bl_bright": 40}' http://stuffymeter-a1b2c3.local/api/config
```

## Releases & Downloads

Pre-built firmware binaries, factory images, 3D-printable enclosure STLs, and the printable Quickstart PDF are published in [chiehmin/stuffy-meter-releases](https://github.com/chiehmin/stuffy-meter-releases/releases/latest).
