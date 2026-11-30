# MQTT & Home Assistant

## Option 1: Home Assistant Integration via HACS (Recommended — No MQTT Needed)

If you do not already run an MQTT broker, install the official **[ha-stuffy-meter](https://github.com/chiehmin/ha-stuffy-meter)** HACS integration for 100% local automatic mDNS discovery and direct polling — zero broker configuration needed:

[![Open your Home Assistant instance and open a repository inside the Home Assistant Community Store.](https://my.home-assistant.io/badges/hacs_repository.svg)](https://my.home-assistant.io/redirect/hacs_repository/?owner=chiehmin&repository=ha-stuffy-meter&category=integration)

1. Click the badge above (or add `https://github.com/chiehmin/ha-stuffy-meter` as a custom **Integration** repository in HACS), click **Download**, and restart Home Assistant.
2. Open **Settings → Devices & services** — your Stuffy Meter appears automatically under **Discovered**. Click **Add** (or **Configure**) and confirm (admin password is optional and only needed for **Restart**, **Check for updates**, and **Firmware** OTA installation when an admin password is set on the monitor).
3. **In-app OTA firmware updates:** the native **Firmware** update entity surfaces new releases in **Settings → Updates** and on the device page with release notes links, live download progress (0–100%), and one-click OTA installation (plus a **Check for updates** button and **Firmware version** sensor).

![Home Assistant auto-discovery and Stuffy Meter setup dialog](img/user_guide/ha-setup-en.png)

![Stuffy Meter device page in Home Assistant showing live sensors, firmware update controls, and diagnostics](img/user_guide/ha-device-en.png)

![Home Assistant firmware update dialog for Stuffy Meter showing installed and available versions, release notes link, and Update button](img/user_guide/ha-ota-en.png)

---

## Option 2: Built-in MQTT Auto-Discovery (Web Dashboard)

1. Open your monitor's web dashboard and go to **Settings > Integrations > MQTT**.
2. Toggle **MQTT** on, then enter your **Broker address** (e.g. `mqtt://192.168.1.10:1883`), **Username**, and **Password**.
3. Keep **Home Assistant discovery** turned on (default) and click **Save** — settings apply immediately without rebooting.
4. Your Stuffy Meter appears automatically in Home Assistant under **Settings > Devices & services > MQTT** with all sensors plus **Identify** and **Reboot** buttons.

## MQTT

Base topic `B` = setting `mqtt_prefix`, or `stuffymeter/<id>` when empty.

| Topic | Dir | Retain | Payload |
| --- | --- | --- | --- |
| `B/status` | out | yes | `online` / `offline` (last will) |
| `B/state` | out | no | the `readings` object of `/api/status`, every `mqtt_interval` s and on level changes |
| `B/health` | out | no | `{"device": {...}, "network": {...}, "sensors": {...}, "ota": {...}}` (objects of `/api/status`, plus `power` on boards 4.x) every 60 s and when the power state changes |
| `B/cmd` | in | - | `{"cmd": "...", "id": "optional", "auth": "<admin_pass when set>", ...args}` |
| `B/cmd/result` | out | no | `{"id": ..., "cmd": "...", "ok": true, "error": null, "result": {...}}` |
| `B/log` | out | no | log lines, only while `{"cmd":"log","enable":true}` is active (rate limited) |

Commands: `reboot`, `identify {seconds}`, `publish`, `set {"values": {...}}`,
`calibrate_co2 {ppm}`, `calibrate_temperature {reference_c}`,
`ota {url, sha256}`, `ota_check {install}`, `ota_confirm`, `rollback`,
`portal {enable}`, `log {enable, minutes}` (forwarding switches itself off
after `minutes`, default 10, max 120).

When `admin_pass` is set, every command except `identify`, `publish` and
`reboot` must carry `"auth": "<admin_pass>"` (otherwise `ok:false`, error
`unauthorized ...`). The three exceptions only cause harmless actions and are
what the Home Assistant buttons send, so the password never has to appear in
the retained discovery messages; protect the broker itself with
`mqtt_user`/`mqtt_pass`.

Home Assistant discovery (`mqtt_ha`, default on): retained configs under
`homeassistant/<component>/stuffymeter_<id>/<object>/config` for CO2, temperature,
humidity, VOC index, dew point, air-quality level, Wi-Fi RSSI, uptime and free
heap (diagnostic), plus `reboot` and `identify` buttons. Boards 4.x add a
battery percent sensor (device class `battery`), the battery voltage
(diagnostic, `suggested_display_precision` 2), a `power` binary sensor
(on = USB) and a `battery_charging` binary sensor, all read from
`B/health`. All share the device `stuffymeter_<id>` and `availability_topic
B/status`. Re-published when Home Assistant announces `online` on
`homeassistant/status`.
