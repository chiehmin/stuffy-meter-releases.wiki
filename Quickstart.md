# Stuffy Meter Quickstart

> **Languages:** **English** | [[繁體中文|快速入門指南]]

Welcome to **Stuffy Meter** — a Wi-Fi air-quality monitor measuring **CO₂**, **temperature**, **relative humidity**, **dew point**, **absolute humidity**, and **VOC index** (volatile organic compounds).

![Stuffy Meter on desk](img/user_guide/device-photo-en.jpg)

Everything you need to set up and manage your monitor is built directly into its web dashboard — no extra apps, cables, or cloud accounts are required.

> **Tip — Find your monitor automatically:** Once your monitor is on your Wi-Fi, open **[cmwang.dev/stuffy-meter/discovery/](https://cmwang.dev/stuffy-meter/discovery/)** on any phone or computer on the same network to automatically discover your Stuffy Meter(s) and jump straight to their dashboard.

| | USB edition | Battery edition |
| --- | --- | --- |
| **Power** | USB-C | USB-C + 18650 backup battery (keeps running for 2–3 days during a power cut) |
| **How to tell** | No side switch (`rev 3.2`) | Slide switch (`BAT ON / OFF`) on the right side (`rev 4.1`) |

Steps marked **Battery edition** apply only to the Battery edition.

## Table of Contents

1. [What you need](#1-what-you-need)
2. [Power it on](#2-power-it-on)
3. [Connect to Wi-Fi](#3-connect-to-wi-fi)
4. [Find your monitor & use the web dashboard](#4-find-your-monitor--use-the-web-dashboard)
5. [Recommended settings](#5-recommended-settings)
6. [Calibration](#6-calibration)
7. [Push alerts, webhooks & automatic ventilation](#7-push-alerts-webhooks--automatic-ventilation)
8. [Firmware updates (Over Wi-Fi)](#8-firmware-updates-over-wi-fi)
9. [Home Assistant & smart home integrations (optional)](#9-home-assistant--smart-home-integrations-optional)
10. [Button, LED & screen guide](#10-button-led--screen-guide)
11. [Troubleshooting](#11-troubleshooting)

---

## 1. What you need

- Your Stuffy Meter, a USB-C cable, and any standard 5 V USB power adapter (phone charger).
- **Battery edition:** one **flat-top, unprotected 18650 Li-ion cell** (2500–3500 mAh, purchased separately — protected or button-top cells are a few millimeters longer and will not fit; battery protection is already built into the Stuffy Meter board).
- A **2.4 GHz** Wi-Fi network and its password *(the monitor does not support 5 GHz-only Wi-Fi)*.
- A phone, tablet, or computer with a web browser on the same Wi-Fi.

> **Best placement:** Place the monitor at desk or shelf height with open airflow around the vents. Avoid direct sunlight, air-conditioning vents, humidifiers, open window drafts, or breathing directly onto the sensor, as these can temporarily skew temperature and CO₂ readings.

---

## 2. Power it on

Plug the monitor into USB-C power. The start-up screen shows the firmware version and checks the sensors:

- **First time (or after a reset):** the screen shows the **Wi-Fi setup** page with a QR code and its setup Wi-Fi name (`StuffyMeter-xxxxxx`), and the LED blinks slowly.
- **Already configured:** the screen shows your live readings.

![Wi-Fi setup QR code screen on Stuffy Meter](img/user_guide/tft-setup-en.png)

> **Warm-up note:** CO₂ readings settle within a few minutes. The VOC index shows *warming up* for the first minute; afterwards, `100` represents your room's baseline air quality (higher values indicate cooking, cleaning, or other VOC sources).

### Battery edition: installing the 18650 backup cell

*(Skip this section if you have the USB edition.)*

1. Slide the power switch on the right side to **OFF** and unplug USB-C.
2. Gently lift the top lid straight off using the fingernail pry notches along the upper seam on the left and right sides *(the four walls and screen stay seated in the base)*.
3. Insert the 18650 cell with **`+` facing right** (toward the slide switch; **double-check polarity** and never insert the cell backwards).
4. Lower the top lid straight down until it clicks all around, slide the switch to **BAT ON**, and plug USB-C back in.

![Battery edition status icons: charging, full, and on battery](img/user_guide/tft-battery-strip.png)

| Status bar icon | Meaning |
| --- | --- |
| Bolt + battery | Charging (temperature and humidity icons and values turn amber while the charger warms the board) |
| Green battery | Fully charged |
| Battery + `%` | Running on backup battery (USB power lost) |
| Red `/` over battery | No battery installed, or slide switch is OFF |

While on battery, the monitor automatically saves power (30 s CO₂ interval, dimmer screen, slower Wi-Fi retries if the router is also down). If the cell runs empty, the monitor safely sleeps until USB power returns and restarts automatically.

---

## 3. Connect to Wi-Fi

1. **Join the setup Wi-Fi:** scan the QR code on the monitor's screen with your phone camera, or manually connect to the Wi-Fi network **`StuffyMeter-xxxxxx`** (no password).
2. **Open the setup page:** it usually opens automatically. If not, open **`http://192.168.4.1/`** in your browser.
   > **Phone says "No Internet"?** That is normal — the setup hotspot is local only. Tap **Keep / Stay Connected** (if `http://192.168.4.1/` still does not load, temporarily turn off mobile/cellular data during setup).
3. **Select your Wi-Fi:** tap your **2.4 GHz** Wi-Fi network and enter its password.
4. **Personalize in one step:** optionally enter a **Room name** (e.g. `Living Room` or `客廳` — shown on the monitor's screen, web dashboard, Telegram alerts, and Home Assistant immediately). **Language** and **Time zone** are auto-detected from your browser so the clock, night mode, and interface work right away *(you can adjust them here or anytime later in Settings)*.
5. **Set an admin password:** choose a password (at least 6 characters, no `:`) and confirm it. This protects your settings and updates (username is always `admin`), while readings stay viewable by anyone on your home network. *(Ticking **Skip** leaves settings open to anyone on your Wi-Fi.)*
6. Tap **Connect**. Once connected, the page displays your monitor's local addresses — for example `http://192.168.0.42/` and `http://stuffymeter-a1b2c3.local/` — plus a direct link to **Settings** for night mode and Telegram alerts.
7. Switch your phone back to your home Wi-Fi and open that address (or scan the monitor's **Dashboard QR Code** page, or visit **[cmwang.dev/stuffy-meter/discovery/](https://cmwang.dev/stuffy-meter/discovery/)** to find it automatically).

![Phone Wi-Fi setup page](img/user_guide/web-setup-portal-en.png)

The temporary `StuffyMeter-xxxxxx` hotspot closes automatically one minute after connecting.

> **Moving to another Wi-Fi later:** hold the **MODE** button for **3 seconds** and release it to reopen the Wi-Fi setup hotspot.

---

## 4. Find your monitor & use the web dashboard

### Option A — Scan the on-device Dashboard QR code (fastest on a phone)

Short-press **MODE** on your Stuffy Meter until the **Dashboard** QR code page appears (right after **Device info**), then scan it with your phone camera. The QR code encodes `http://<current-IP>/`, opening the live web dashboard directly on iOS and Android without relying on `.local` mDNS.

![On-device Dashboard QR code screen on Stuffy Meter](img/user_guide/tft-qr-en.png)

### Option B — Automatic discovery (great for multiple monitors)

Open **[cmwang.dev/stuffy-meter/discovery/](https://cmwang.dev/stuffy-meter/discovery/)** on any phone, tablet, or computer connected to the same Wi-Fi, then click **Scan Network** (allow Local Network Access if your browser prompts). It automatically discovers all Stuffy Meter devices on your LAN, shows live readings, lets you blink a monitor's LED to identify it, and opens its dashboard with one tap — you can even install it to your home screen as an app.

![Stuffy Meter automatic discovery at cmwang.dev/stuffy-meter/discovery/](img/user_guide/web-finder-en.png)

### Option C — Direct address

Open `http://stuffymeter-xxxxxx.local/` or the monitor's IP address directly in any browser on your Wi-Fi. You can always check both addresses on the monitor's **Device info** or **Dashboard** QR code screens.

### Understanding your readings

| Air quality | CO₂ (ppm) | VOC index | What it means & what to do |
| --- | --- | --- | --- |
| **Good** (Green) | `< 800` | `< 150` | Fresh indoor air — comfortable for focus and sleep. |
| **Moderate** (Yellow) | `800–1200` | `150–250` | Getting slightly stuffy — consider cracking a window or running a fan. |
| **Poor** (Orange) | `1200–1600` | `250–400` | Stuffy air that can cause drowsiness or headaches — ventilate soon. |
| **Bad** (Red) | `> 1600` | `> 400` | Poor ventilation or strong fumes (cooking, cleaning, smoke) — open windows now. |

> **Tip:** Outdoor fresh air is around **420 ppm CO₂**. A **VOC index of `100`** is your room's normal average (relative to the past 24 hours). Comfortable indoor relative humidity is typically **40–60 %**.

### Web dashboard tabs

![Stuffy Meter web dashboard](img/user_guide/web-dashboard-en.png)

| Tab | What you can do |
| --- | --- |
| **Dashboard** | Live CO₂, temperature, humidity, VOC index, dew point, air-quality rating, **Insights** (CO₂ + VOC ventilation guidance, comfort & mold risk, 7-day CO₂ & VOC summary with daily breakdown), interactive **1 hour**, **24 hours**, and **7 days** charts, and 1-click **CSV** history export |
| **Settings** | Customize name, language, time zone, screen style & ambient background, brightness, night mode, thresholds, Telegram alerts, HTTP Webhooks, MQTT, and updates |
| **Device** | View sensor/network health and regulatory E-Label, run sensor self-tests, and calibrate **temperature** and **CO₂** |
| **Firmware** | Check for updates, install over Wi-Fi, or adjust the automatic nightly update window |
| **Logs** | Live diagnostic log viewer |

![Dashboard Insights showing ventilation guidance, mold risk warning, and expanded 7-day CO₂ & VOC daily breakdown](img/user_guide/web-insights-en.png)

### Install as an app on your phone (PWA)

Both the monitor's dashboard and **[cmwang.dev/stuffy-meter/discovery/](https://cmwang.dev/stuffy-meter/discovery/)** support installation as a standalone app icon:
- **iPhone / iPad (Safari):** tap **Share** (`↑`), then **Add to Home Screen**.
- **Android (Chrome) / Desktop (Chrome / Edge):** tap the install banner at the top of the page (or browser menu > **Install app** / **Add to Home screen**).

---

## 5. Recommended settings

Open the **Settings** tab (log in as user **`admin`** with your admin password). Changes take effect immediately without rebooting unless noted.

![Settings tab showing System options](img/user_guide/web-settings-en.png)

| Setting | What it does |
| --- | --- |
| **Device name** | Friendly room name (e.g. `Living Room` or `客廳`). Shown in the web dashboard, the monitor's TFT dashboard header (default Split gauge style), Telegram alerts, and Home Assistant. |
| **Language** | Display language (`English` or `繁體中文`) for the monitor screen, Telegram notifications, and web dashboard default. |
| **Time zone** | Time zone string for the on-screen clock, night mode, and nightly updates (default `CST-8` for UTC+8; copy yours from the table below). |
| **Screen style** | Choose among 3 on-device dashboard layouts: **Split gauge (default)**, **Desk buddy**, or **Live trend** *(applied live with no reboot)*. |
| **Ambient background** | Control the status-tinted screen backdrop across all 3 styles: **Off (pure black, default)**, **Alerts only** (full crimson/violet wash when air quality is *Bad*), or **Always on** (subtle status-colored wash with pure white CO₂ digits). |
| **Screen brightness / Dim after idle** | Adjust screen brightness (5–100 %) and optionally dim or turn off the screen after inactivity. |
| **Night mode** | Automatically dim or turn off the screen during sleeping hours (e.g. `22` to `7` at `0 %`); pressing **MODE** wakes the screen for 30 seconds. |
| **Auto-cycle pages** | Automatically rotate through the readings and trend chart screens every N seconds (`0` = stay on main screen). |
| **Use Fahrenheit (°F)** | Switch temperature display between °C and °F. |
| **CO₂ / VOC alert thresholds** | Customize when air quality changes from *Good* -> *Moderate* -> *Poor* -> *Bad* (defaults: CO₂ 800 / 1200 / 1600 ppm; VOC 150 / 250 / 400). |
| **Battery brightness / Screen off on battery** | *(Battery edition)* Lower brightness or keep the screen off during power cuts to maximize battery runtime (pressing **MODE** wakes it for 30 s). |

![Settings tab showing Display and LED options: Screen style, Ambient background, and brightness controls](img/user_guide/web-settings-display-en.png)

**Common time zone strings (copy & paste into *Time zone*):**

| Region | Value |
| --- | --- |
| Singapore / Hong Kong (UTC+8) | `CST-8` |
| Japan / South Korea (UTC+9) | `JST-9` |
| US Pacific (Los Angeles / Seattle) | `PST8PDT,M3.2.0,M11.1.0` |
| US Eastern (New York / Toronto) | `EST5EDT,M3.2.0,M11.1.0` |
| UK (London) | `GMT0BST,M3.5.0/1,M10.5.0` |
| Central Europe (Berlin / Paris) | `CET-1CEST,M3.5.0,M10.5.0/3` |
| Australia Eastern (Sydney / Melbourne) | `AEST-10AEDT,M10.1.0,M4.1.0/3` |

---

## 6. Calibration

![Device tab showing sensor status and Temperature / CO2 calibration](img/user_guide/web-device-en.png)

### Temperature calibration

The electronics and backlight warm the enclosure slightly, which the monitor compensates for automatically. For the best accuracy:

1. Let the monitor run for **1–2 hours** in its normal location with the case closed.
2. Place a trusted reference thermometer beside it.
3. Open **Device > Temperature calibration**, enter the reference temperature, and save.

*(Repeat if you significantly change screen brightness or night mode.)*

### CO₂ calibration

- **Automatic:** by default, automatic self-calibration (ASC) keeps CO₂ accurate as long as the room receives fresh outdoor air (~400 ppm) about once a week.
- **Manual:** place the monitor outdoors or by a wide-open window for **at least 3 minutes**, then open **Device > CO₂ forced recalibration**, enter `420` (typical outdoor CO₂), and calibrate.

---

## 7. Push alerts, webhooks & automatic ventilation

Receive instant phone notifications whenever CO₂ or VOC exceeds your threshold, plus recovery notifications when the air clears — directly from the monitor over Wi-Fi, with no hub or subscription required. You can also trigger local smart plugs and relays (Shelly, Tasmota, ESPHome, or Home Assistant webhooks) to turn on a fan or air purifier automatically and turn it off once the air recovers.

> **How alerts & recovery trigger (Telegram & HTTP Webhook):** To prevent rapid `Alert → Recovered → Alert` spam or fan short-cycling when readings hover near your threshold, alerts fire after CO₂ or VOC stays at or above the threshold for **30 seconds**, and recovery fires after readings stay below the hysteresis margin (**6% below threshold** for CO₂, capped at 200 ppm; **10% below threshold** for VOC, capped at 50) for **3 continuous minutes**. This short delay is normal behavior — not a sensor or notification fault. For alert-only webhooks (with **Recovery URL** left empty), your **Alert cooldown** is also enforced across recovery-to-alert transitions.

### 7.1 Telegram push alerts & `/status` bot

1. Open Telegram, message **`@BotFather`**, send `/newbot`, follow the prompts, and copy your **Bot token** (looks like `123456789:AAH...`).
2. Open your new bot in Telegram and tap **Start** (or add it to a family group).
3. Find your **Chat ID** using **`@userinfobot`** in Telegram (or use `@yourchannel` for a public channel).
4. On the monitor's web dashboard, go to **Settings > Telegram alerts**:
   - Turn on **Enable Telegram alerts**.
   - Paste your **Bot token** and **Chat ID**.
   - Optionally choose **Notify when air is** (`Moderate`, `Poor`, or `Bad` — using the centralized levels in **Alerts and thresholds**) and **Alert cooldown** (default 60 minutes).
   - Optionally enable **Enable /status command** so you can send `/status` to your bot anytime to get live readings.
5. Click **Save**, then click **Send test message** to verify delivery.

> **Multiple monitors:** You can safely share **one Bot token and Chat ID** across multiple Stuffy Meters for push alerts (every alert includes the room name). However, Telegram only allows **one** device per Bot token to poll **`/status`** commands at a time — enabling it on multiple monitors with the same token causes conflicts (`HTTP 409`) and missed replies. If you want `/status` on every monitor, create one bot per room in **`@BotFather`** and add all of them to the same family group chat.

> **Tip (Bot avatar):** Want your Telegram bot to display the Stuffy Meter logo? Download [`stuffy_meter_icon_512.png`](https://github.com/chiehmin/stuffy-meter-releases/releases/latest/download/stuffy_meter_icon_512.png) (vector [`stuffy_meter_icon.svg`](https://github.com/chiehmin/stuffy-meter-releases/releases/latest/download/stuffy_meter_icon.svg) also available), then send `/setuserpic` to **`@BotFather`** and upload it.

**Settings:**

![Telegram alerts settings card](img/user_guide/web-telegram-en.png)

**Result — example alert in Telegram:**

![Example Stuffy Meter Telegram air-quality alert notification](img/user_guide/telegram-alert-en.png)

For more details, see [[Telegram Alerts|Telegram-Alerts]].

### 7.2 Generic HTTP Webhook (LINE, ntfy, Discord, Slack, Pushover, IFTTT / n8n)

Go to **Settings > HTTP Webhook**, turn on **Enable HTTP webhook**, choose **HTTP method** (`POST` or `GET`), fill in **Alert URL** (and optionally **Alert payload**, **Recovery URL**, **Recovery payload**, and **Authorization header**), click **Save**, then click **Test alert** or **Test recovery**.

Supported template placeholders:
- **URLs (`GET` & `POST`):** `{event}` (`alert`/`recovery`/`test`), `{device_id}`, `{level}`, `{co2}`, `{voc}`, `{temp}`, `{rh}`.
- **POST payloads (`Alert payload` / `Recovery payload`):** all URL placeholders plus `{device}` and `{message}` *(localized full summary; automatically JSON-escaped with `Content-Type: application/json` when the payload starts with a JSON object or array such as `{"..."}` or `[...]`, otherwise sent as `text/plain; charset=utf-8`)*.

Leave **Alert payload** empty on `POST` to send the default structured JSON (`event`, `device`, `device_id`, `level`, `co2_ppm`, `voc_index`, `temperature_c`, `humidity_rh`, `message`). Leave **Recovery payload** empty to reuse **Alert payload** on recovery.

| Service | Method | Alert URL *(paste same into Recovery URL for recovery alerts)* | Alert payload (POST) | Authorization header |
| --- | --- | --- | --- | --- |
| **LINE Messaging API** | `POST` | `https://api.line.me/v2/bot/message/push` | `{"to":"U...","messages":[{"type":"text","text":"{message}"}]}` | `Bearer <Channel Access Token>` |
| **ntfy.sh (zero-bot)** | `POST` | `https://ntfy.sh/stuffy-home-9f3a` | `{message}` | *(optional `Bearer <token>`)* |
| **Discord** | `POST` | `https://discord.com/api/webhooks/<id>/<token>` | `{"content":"{message}"}` | *(empty)* |
| **Slack** | `POST` | `https://hooks.slack.com/services/T.../B.../XXX` | `{"text":"{message}"}` | *(empty)* |
| **Pushover** | `POST` | `https://api.pushover.net/1/messages.json` | `{"token":"<APP>","user":"<USER>","message":"{message}"}` | *(empty)* |
| **IFTTT / Make / n8n** | `POST` | Your webhook URL | *(leave empty for default JSON)* | *(optional)* |

### 7.3 Automatic ventilation (Shelly, Tasmota & Home Assistant)

Use the exact same **Settings > HTTP Webhook** card with distinct **Alert URL** (called once CO₂ or VOC stays at or above your threshold for 30 s) and **Recovery URL** (called once air stays below the hysteresis margin — 6% below threshold for CO₂ / 10% for VOC — for 3 minutes, so fans never short-cycle):

- **Shelly smart plug / relay (Gen1/Gen2 HTTP):**
  - **HTTP method:** `GET`
  - **Alert URL:** `http://192.168.1.50/relay/0?turn=on`
  - **Recovery URL:** `http://192.168.1.50/relay/0?turn=off`
- **Shelly Gen2 RPC (`POST`):**
  - **HTTP method:** `POST`
  - **Alert URL & Recovery URL:** `http://192.168.1.50/rpc/Switch.Set`
  - **Alert payload:** `{"id":0,"on":true}` · **Recovery payload:** `{"id":0,"on":false}`
- **Tasmota smart plug:**
  - **HTTP method:** `GET`
  - **Alert URL:** `http://192.168.1.51/cm?cmnd=Power%20On`
  - **Recovery URL:** `http://192.168.1.51/cm?cmnd=Power%20Off`
- **Home Assistant webhook automation:**
  - **HTTP method:** `POST` *(leave payload empty to send structured JSON with `event`, `co2_ppm`, `voc_index`, and `device`)*
  - **Alert URL:** `http://homeassistant.local:8123/api/webhook/stuffy_fan_on`
  - **Recovery URL:** `http://homeassistant.local:8123/api/webhook/stuffy_fan_off`

> **Tip:** Set **CO₂ alert threshold** in **HTTP Webhook** to `1000` or `1200` ppm if you want your exhaust fan or air purifier to start earlier than the monitor's red `1600` ppm alarm.

---

## 8. Firmware updates (Over Wi-Fi)

Your Stuffy Meter updates itself over Wi-Fi — no USB cable is needed.

![Firmware tab showing Automatic updates and Upload firmware](img/user_guide/web-firmware-en.png)

- **Automatic updates (on by default):** the monitor checks GitHub for new releases and installs updates automatically at night (default **02:00–05:00** local time; Battery edition updates only while on USB power). If a new version ever fails health checks, the monitor **automatically rolls back** to the previous working version.
- **Update immediately:** open the **Firmware** tab, click **Check now**, and if an update is available click **Update now**.
- **Manual file upload:** download the `.bin` matching your board (`board3.2.bin` for USB edition or `board4.1.bin` for Battery edition — *not* `_factory.bin`) from [Releases](https://github.com/chiehmin/stuffy-meter-releases/releases/latest) and upload it under **Firmware > Upload firmware**.
- **USB-C browser reinstall / recovery:** if you ever need to reinstall firmware over USB-C (for example on a blank or unbootable board), open **[cmwang.dev/stuffy-meter/flash/](https://cmwang.dev/stuffy-meter/flash/)** in Chrome or Edge on macOS, Windows, or Linux — no software installation required.

All Wi-Fi credentials, room name, calibration, and settings are preserved across updates.

### Privacy & anonymous diagnostics

To help spot firmware crashes, sensor faults, and OTA rollbacks early — and understand which features are used — Stuffy Meter sends a brief anonymous health and feature-usage summary once a day (plus a structured crash summary if the firmware ever reboots abnormally) via Google Analytics 4 Measurement Protocol (`non_personalized_ads: true`).

- **Zero personal data:** no Wi-Fi SSID, hostname, room name, raw MAC address, or air-quality readings (CO₂, temperature, humidity, VOC) are ever sent. Devices are identified only by a one-way hashed anonymous ID.
- **Easy opt-out:** uncheck **Send anonymous health & crash telemetry** during Wi-Fi setup, or turn off **Anonymous telemetry** anytime under **Settings → System**.

---

## 9. Home Assistant & smart home integrations (optional)

### Home Assistant — Direct Local Integration (Recommended, no MQTT needed)

The official HACS integration **[ha-stuffy-meter](https://github.com/chiehmin/ha-stuffy-meter)** connects directly to your Stuffy Meter over your local Wi-Fi — **100% local, zero cloud, and no MQTT broker required**:

[![Open your Home Assistant instance and open a repository inside the Home Assistant Community Store.](https://my.home-assistant.io/badges/hacs_repository.svg)](https://my.home-assistant.io/redirect/hacs_repository/?owner=chiehmin&repository=ha-stuffy-meter&category=integration)

1. **Install via HACS:** click the **Open HACS Repository** button above (or in Home Assistant open **HACS → `⋮` → Custom repositories**, add `https://github.com/chiehmin/ha-stuffy-meter` with category **Integration**, and search for **Stuffy Meter**), click **Download**, and restart Home Assistant.
2. **Automatic discovery:** after restarting, go to **Settings → Devices & services**. Any Stuffy Meter on your Wi-Fi appears automatically under **Discovered** — click **Add** (or **Configure**) and confirm. *(You can also add it manually by IP or `stuffymeter-xxxxxx.local`.)*
3. **Ready to use:** all sensors (CO₂, temperature, humidity, VOC index, dew point, absolute humidity, air quality, Wi-Fi signal, uptime, firmware version, plus battery & USB power on Battery edition), update availability status, and the **Identify** button work with no password. Enter your admin password in the integration options only if you set one on the monitor and want to trigger **Restart**, **Check for updates**, or **Firmware** OTA installation from Home Assistant. Renaming your monitor (`Device name`) or updating firmware syncs automatically.
4. **In-app OTA firmware updates:** the native **Firmware** update entity surfaces new releases automatically in **Settings → Updates** and on the device page with release notes links, live download progress (0–100%), and one-click OTA installation. Click **Check for updates** anytime to check immediately.

**Setup — automatic discovery & confirmation:**

![Home Assistant auto-discovery and Stuffy Meter setup dialog](img/user_guide/ha-setup-en.png)

**Result — Stuffy Meter device, live sensors & firmware update status in Home Assistant:**

![Stuffy Meter device page in Home Assistant showing live sensors, firmware update controls, and diagnostics](img/user_guide/ha-device-en.png)

**One-click OTA firmware update directly in Home Assistant:**

![Home Assistant firmware update dialog for Stuffy Meter showing installed and available versions, release notes link, and Update button](img/user_guide/ha-ota-en.png)

### Home Assistant — Built-in MQTT Auto-Discovery (Alternative)

Already running an MQTT broker? Open **Settings → Integrations → MQTT** on your monitor's web dashboard, toggle **MQTT** on, enter your MQTT broker address (e.g. `mqtt://192.168.1.10:1883`), username, and password, keep **Home Assistant discovery** turned on, and click **Save**. See [[MQTT & Home Assistant|MQTT-and-Home-Assistant]].

### Prometheus, Grafana & REST API

Live JSON readings (`/api/status`), history (`/api/history`), and Prometheus metrics (`/metrics`) are available directly on port 80. For multi-room long-term history (5-year retention), pre-built Grafana dashboards, alert rules in Docker, and `/metrics` scraping & PromQL reference, see [[Prometheus & Grafana|Prometheus-and-Grafana]]. For JSON endpoint details, see [[REST API|REST-API]].

---

## 10. Button, LED & screen guide

![On-device TFT screens: Main Dashboard, 24 h Trend Chart, and Device Info](img/user_guide/tft-screens-en.png)

### Dashboard styles & ambient background

Customize the main TFT dashboard anytime under **Settings > Display and LED** *(changes apply live without rebooting)*:

![Three selectable on-device dashboard styles: Split gauge (default), Desk buddy, and Live 1h trend](img/user_guide/tft-styles-en.png)

- **Split gauge (default):** oversized Bold CO₂ readout, custom room name, and a 4-segment spectrum bar with a live position marker on the left; temperature (thermometer icon), relative humidity (droplet icon), and VOC index (Stuffy Meter 3-line wind logo) aligned cleanly in two columns on the right.
- **Desk buddy:** 260° rounded arc gauge with an expressive face showing air quality at a glance (smiling for *Good*, calm for *Moderate*, uneasy for *Poor*, `X X` for *Bad*, and `> <` for high VOC) on the left; CO₂, temperature, humidity, and a VOC bar on the right.
- **Live trend:** Bold CO₂ readout with a 15-minute trend arrow (`▲` rising / `▼` falling / `→` steady) and aligned climate/VOC stack on top, paired with a live **1-hour CO₂ sparkline** at the bottom so you see rising or clearing trends without pressing a button.
- **Ambient background (works with all 3 styles):** defaults to **Off (pure black)** for maximum contrast and low night glow (highlighting *Bad* air with a crisp non-occluding red perimeter frame). Switch to **Alerts only** for a full crimson/violet wash only during *Bad* air alerts, or **Always on** for an always-active status-tinted backdrop with pure white CO₂ digits.

### Buttons

| Action | Result |
| --- | --- |
| **Short press** `MODE` | Switch to next screen page (or wake screen if dimmed/off) |
| **Double press** `MODE` | Jump back to main readings page |
| **Hold 3 s, then release** `MODE` | Open or close the Wi-Fi setup hotspot (`StuffyMeter-xxxxxx`) |
| **Hold 10 s** `MODE` | Factory reset (countdown shown on screen; release early to cancel) |
| **Press `↻` pinhole** | Hardware restart (use a paper clip) |

**Screen pages (short-press `MODE` to cycle; labeled `BOOT` on earlier enclosures):** Main dashboard -> CO₂ (1 h) -> CO₂ (24 h) -> Temperature & Humidity (24 h) -> VOC index (24 h) -> Device info (IP, hostname, Wi-Fi, firmware) -> Dashboard QR code (`http://<ip>/`). Returns to the main screen after 1 minute of inactivity *(auto-cycle skips the QR page to stay on readings and info)*. To view the **Regulatory E-Label** on-screen, short-press `MODE` to **Device info** and double-press `MODE` (or view it under **Device > Regulatory & Compliance** in the web dashboard).

### Status LED

| LED pattern | Meaning |
| --- | --- |
| Short blip every 3 s | Normal operation |
| Slow blink (1 Hz) | Connecting to Wi-Fi, or setup hotspot open |
| Fast blink (5 Hz) | Sensor error (recovering automatically) |
| Double blink | Air quality is **Bad** |
| Rapid flicker | Firmware update in progress, or *Identify* active |

---

## 11. Troubleshooting

| Problem | Solution |
| --- | --- |
| **Cannot join Wi-Fi** | Confirm your network is **2.4 GHz** (not 5 GHz-only) and double-check the password. Hold **MODE** for 3 seconds to reopen Wi-Fi setup. |
| **Cannot find the monitor / `.local` does not open** | Short-press **MODE** until the **Dashboard** QR code page appears and scan it with your phone camera (opens `http://<ip>/` directly without mDNS), or open **[cmwang.dev/stuffy-meter/discovery/](https://cmwang.dev/stuffy-meter/discovery/)** and click **Scan Network**. |
| **Forgot admin password** | Hold **MODE** for **10 seconds** to factory reset, then reconnect via the Wi-Fi setup hotspot. |
| **Temperature reads slightly high** | Allow 1–2 hours of warm-up with the case closed, then calibrate under **Device > Temperature calibration**. |
| **Battery edition won't turn on with a new cell** | Plug in USB-C once with the switch at **BAT ON** to wake the battery protection circuit. |
| **Battery edition screen goes black after a long outage** | The battery reached its safe cutoff level; it restarts automatically once USB power returns. |
| **Screen stays black after plugging in** | Make sure the **MODE** button is not stuck pressed while plugging in USB-C, then unplug and replug. |
| **Need to reinstall or recover firmware over USB-C** | Connect a USB-C data cable to a computer running Chrome or Edge, open **[cmwang.dev/stuffy-meter/flash/](https://cmwang.dev/stuffy-meter/flash/)**, choose your edition (USB or Battery), and click **Flash Firmware**. Hold **MODE** while plugging in USB-C if the board is unresponsive. |
