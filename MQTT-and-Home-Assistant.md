# MQTT & Home Assistant

## Quick MQTT Examples

Configure your broker via the dashboard (**Settings > MQTT**) or `POST /api/config`:

```sh
curl -u admin:<password> -H 'Content-Type: application/json' \
     -d '{"mqtt_uri": "mqtt://192.168.1.10:1883", "mqtt_user": "stuffymeter", "mqtt_pass": "secret"}' \
     http://stuffymeter-a1b2c3.local/api/config
```

### Subscribe to readings and health

```sh
mosquitto_sub -h 192.168.1.10 -u stuffymeter -P secret -t 'smartaq/a1b2c3/#' -v
```

### Send remote commands

```sh
# Flash the LED & screen (no auth needed)
mosquitto_pub -h 192.168.1.10 -u stuffymeter -P secret \
  -t 'smartaq/a1b2c3/cmd' -m '{"cmd": "identify", "seconds": 10}'

# Change a setting (include "auth" when admin_pass is set)
mosquitto_pub -h 192.168.1.10 -u stuffymeter -P secret \
  -t 'smartaq/a1b2c3/cmd' -m '{"cmd": "set", "id": "1", "auth": "<admin_pass>", "values": {"bl_bright": 30}}'
```

## MQTT

Base topic `B` = setting `mqtt_prefix`, or `smartaq/<id>` when empty.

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
`homeassistant/<component>/smartaq_<id>/<object>/config` for CO2, temperature,
humidity, VOC index, dew point, air-quality level, Wi-Fi RSSI, uptime and free
heap (diagnostic), plus `reboot` and `identify` buttons. Boards 4.x add a
battery percent sensor (device class `battery`), the battery voltage
(diagnostic, `suggested_display_precision` 2), a `power` binary sensor
(on = USB) and a `battery_charging` binary sensor, all read from
`B/health`. All share the device `smartaq_<id>` and `availability_topic
B/status`. Re-published when Home Assistant announces `online` on
`homeassistant/status`.
