# Telegram Alerts & Serial Console

## Telegram push notifications

Configured through the `telegram` settings group (`tg_enabled`, `tg_url`,
`tg_token`, `tg_chat_id`, `tg_co2_ppm`, `tg_voc`, `tg_cooldown`, `tg_cmd`).
When `tg_enabled` is on, the monitor sends an HTTPS `POST` to
`<tg_url>/bot<tg_token>/sendMessage` (or directly to `tg_url` when `tg_token`
is empty and `tg_url` includes a path for a custom webhook/proxy) whenever CO2
or VOC reaches the configured threshold (`0` falls back to `co2_t3` /
`voc_t3`). Repeated alerts while air quality remains bad are rate-limited to
`tg_cooldown` minutes (default 60), and one recovery message is sent once
readings drop below threshold hysteresis (50 ppm CO2 / 15 VOC index). When
`tg_cmd` is enabled (off by default to save RAM and power), the monitor
short-polls `getUpdates` (every 15 s on USB, 30 s on battery, paused during
OTA) and replies with the current air quality readings whenever `/status` (or
`/status@<bot>`) is received from `tg_chat_id`. Use `POST /api/telegram/test`
(admin) to verify delivery; it returns `200 {"ok":true}`, `400` if
`tg_url`/`tg_token`/`tg_chat_id` is missing, `409` if another send or OTA is
running, or `502`/`503` with the Telegram error description on delivery
failure.

### Quick Telegram Bot Setup

1. Message `@BotFather` in Telegram, run `/newbot`, and copy the bot token (`123456789:AAH...`).
2. Start a chat with your new bot (or add it to a group) and send any message.
3. Find your numeric chat ID via `https://api.telegram.org/bot<TOKEN>/getUpdates` (look for `"chat":{"id":...}`).
4. Open **Settings > Telegram alerts** on the monitor's dashboard, enter `tg_token` and `tg_chat_id`, enable `tg_enabled`, save, and click **Send test**.
5. Optionally enable `tg_cmd` to reply to `/status` messages in that chat with live readings.

## Serial console

Prompt `aq> ` on the USB-C port (115200 is irrelevant for USB; UART0 in QEMU).
Every command ends with a line `OK` or `ERR <message>`, so tools can script it.

Scripting protocol (used by `aq provision` / `tools/aqtool.py`): send the
command line terminated by `\r` (like Enter); quote arguments containing
spaces with double quotes (`\"` and `\\` escapes, `esp_console_split_argv`
rules). The tool ignores the echo, `aq> ` prompts, ANSI escapes and
interleaved ESP log lines, and waits for a line that is exactly `OK` or
starts with `ERR `. `status` prints its JSON on a single line.

```
help                         list commands
status                       full status JSON on one line
version                      firmware, IDF, build time, board and edition, slot, device id
power                        boards 4.x only: USB, battery volts and percent, state, counters
wifi <ssid> [password]       store Wi-Fi credentials and connect
wifi scan
portal on|off                Wi-Fi setup access point + captive portal
config list | get <key> | set <key> <value> | reset
mqtt <uri> [user] [password] (sets all three) | mqtt off
admin <password>|-           set (or "-" to clear) the admin password
calibrate co2 <ppm>
calibrate temp <reference_c>
selftest
ota <url> [sha256] | ota check [install] | ota confirm | ota rollback | ota status
history [minutes]
identify [seconds]
log <tag|*> <none|error|warn|info|debug|verbose>
i2cscan
tasks                        task list with stack high-water marks
heap
reboot
factory-reset
sim [reset] [<key> <value>]...  QEMU builds only: same keys as POST /api/sim, e.g.
                             sim co2 2500 fault scd41 | sim co2 auto | sim reset
                             (board 4.x: sim usb off vbat 3.5)
```
