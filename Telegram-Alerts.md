# Telegram Alerts

> **Languages:** **English** | [[繁體中文|Telegram-推播設定]]

Receive instant air-quality push alerts and recovery messages on your phone directly from your Stuffy Meter — no cloud account or extra server required.

![Example Stuffy Meter Telegram air-quality alert notification](img/user_guide/telegram-alert-en.png)

## Step-by-Step Setup

1. **Create a bot:** open Telegram, message **`@BotFather`**, send `/newbot`, choose a name and username, and copy the **Bot token** (e.g. `123456789:AAH...`).
   - *Optional — set the Stuffy Meter bot avatar:* download [`stuffy_meter_icon_512.png`](https://github.com/chiehmin/stuffy-meter-releases/releases/latest/download/stuffy_meter_icon_512.png) (vector [`stuffy_meter_icon.svg`](https://github.com/chiehmin/stuffy-meter-releases/releases/latest/download/stuffy_meter_icon.svg) also available), then send `/setuserpic` to **`@BotFather`** and upload it.
2. **Start a chat with your bot:** open your new bot in Telegram and tap **Start** (or add the bot to a family group).
3. **Find your Chat ID:** message **`@userinfobot`** in Telegram to see your numeric user ID (or add it to a group / use `@yourchannel` for a public channel).
4. **Configure your monitor:** open your Stuffy Meter web dashboard -> **Settings > Telegram alerts**:
   - Turn on **Enable Telegram alerts**.
   - Paste your **Bot token** and **Chat ID**.
   - Optionally choose **Notify when air is** (`Moderate`, `Poor`, or `Bad` — using your centralized levels in **Alerts and thresholds**) and **Alert cooldown** (minimum minutes between repeated alerts; default `60`).
   - Optionally turn on **Enable /status command** if you want to send `/status` in Telegram anytime to check live readings.
5. **Save & test:** click **Save**, then click **Send test message**.

![Telegram alert settings](img/user_guide/web-telegram-en.png)

> **Tip:** Set **Language** (`繁體中文` or `English`) and **Device name** (e.g. `Living Room` or `客廳`) under **Settings > System** so every Telegram alert clearly names the room in your preferred language.

## How Alerts, Recovery & Anti-Flapping Work

- **Alert trigger (30 s hold):** sends an alert once CO₂ or VOC stays at or above your threshold continuously for **30 seconds**, filtering out brief spikes (such as breathing near the sensor or a passing VOC plume).
- **Repeat cooldown:** while air stays bad, repeat reminders are rate-limited to your configured **Alert cooldown** (default `60` minutes).
- **Recovery & percentage hysteresis (3 min hold):** sends one **Air Quality Recovered** message only after readings stay below the percentage hysteresis margin continuously for **3 minutes**:
  - **CO₂:** `6%` below threshold (capped at `200 ppm`, e.g. `< 1,504 ppm` at the default `1,600 ppm`, or `< 470 ppm` at `500 ppm`).
  - **VOC:** `10%` below threshold (capped at `50`, e.g. `< 360` at the default `400`, or `< 135` at `150`).
  - If readings bounce back above the clear limit during the 3-minute window, the recovery timer resets automatically — preventing `Alert → Recovered → Alert` spam when air hovers near the threshold.

> **Why didn't an alert or recovery fire immediately?** This delay is intentional anti-flapping behavior (not a sensor or notification fault): brief dips or spikes around the threshold will not trigger repeated `Alert → Recovered → Alert` notifications.

## Using Multiple Monitors

- **Push alerts can share one bot:** Multiple Stuffy Meters can safely use the same **Bot token** and **Chat ID** to send air-quality alerts and recovery messages (`sendMessage` is stateless, and each card shows the room name in its header).
- **`/status` polling is one device per bot token:** The Telegram Bot API only allows a single active `getUpdates` poller per bot token (and rejects `getUpdates` if a webhook is configured on that bot). If two monitors share a bot token with **Enable /status command** turned on, Telegram returns `HTTP 409 Conflict` and replies will be missed as the devices advance the same update offset.
  - **Alerts only (simplest):** Share one bot token across all rooms and leave **Enable /status command** off (or enabled on just one primary monitor).
  - **`/status` on every room:** Create one bot per monitor in **`@BotFather`**, add all of them to the same family group chat, and use that shared group Chat ID on every monitor. Sending `/status` once in the group lets each room reply with its own readings without conflicts.

## Telegram push notifications

Configured through the `telegram` settings group (`tg_enabled`, `tg_url`,
`tg_token`, `tg_chat_id`, `tg_level`, `tg_cooldown`, `tg_cmd`).
When `tg_enabled` is on, the monitor sends an HTTPS `POST` to
`<tg_url>/bot<tg_token>/sendMessage` (or directly to `tg_url` when `tg_token`
is empty and `tg_url` includes a path for a custom webhook/proxy) whenever CO2
or VOC stays at or above the centralized threshold for `tg_level` (`"moderate"` →
`co2_t1`/`voc_t1`, `"poor"` → `co2_t2`/`voc_t2`, `"bad"` → `co2_t3`/`voc_t3`,
default `"bad"`) for 30 s. Repeated alerts while air quality remains above the
selected level are rate-limited to `tg_cooldown` minutes (default 60), and one
recovery message is sent once readings stay below the percentage hysteresis
margin (6 % CO2 capped at 200 ppm / 10 % VOC capped at 50) for 3 min. When
`tg_cmd` is enabled (off by default to save RAM and power), the monitor
short-polls `getUpdates` (every 15 s on USB, 30 s on battery, paused during
OTA) and replies with the current air quality readings whenever `/status` (or
`/status@<bot>`) is received from `tg_chat_id`. Multiple monitors can share the
same `tg_token` and `tg_chat_id` for outbound `sendMessage` alerts, but the
Telegram Bot API only allows one active `getUpdates` poller per bot token (and
rejects `getUpdates` while a webhook is set), so enable `tg_cmd` on at most one
device per bot token — or create one bot token per device and add all bots to a
shared group chat. Use `POST /api/telegram/test`
(admin) to verify delivery; it returns `200 {"ok":true}`, `400` if
`tg_url`/`tg_token`/`tg_chat_id` is missing, `409` if another send or OTA is
running, or `502`/`503` with the Telegram error description on delivery
failure.
