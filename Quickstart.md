# Quick start

From a monitor in its box to its readings on your phone, and to long-term
dashboards for the whole home on the NAS, with Home Assistant if you like.
Setting up a monitor takes about five minutes and a phone is enough. The
dashboards on the NAS are set up once, from a Mac, in about fifteen
minutes. Everything here is explained in more depth in the software and
monitoring guides and in the hardware guide of your edition.

The Stuffy Meter comes in two editions that measure and work the same way.
The board revision is printed on the PCB:

| | USB edition | Battery edition |
| --- | --- | --- |
| Board | rev 3.2 (its silkscreen still says Smart AirQuality Monitor V2) | rev 4.1 |
| Power | USB-C | USB-C, with an 18650 cell that keeps it running through power cuts |
| Case | `stuffy_meter_usb_base.stl`, `stuffy_meter_usb_lid.stl` | `stuffy_meter_battery_base.stl`, `stuffy_meter_battery_lid.stl` |
| Firmware | board 3.2 | board 4.1 |

Steps marked *Battery edition* are for that edition only.

## What you need

- The monitor in its case, a USB-C cable and a USB power supply (any phone
  charger will do).
- **Battery edition:** an 18650 Li-ion cell, flat top, unprotected, 2500 to
  3500 mAh, bought separately. A new rev 4.1 comes as one panel with its
  display board: snap it apart, flash and check the main board without the
  display board, then plug the display board in with USB out and the switch
  OFF (software guide, "Board bring-up checklist"; Battery edition hardware
  guide, "Ordering and assembly").
- A **2.4 GHz** Wi-Fi network and its password. The monitor has no 5 GHz
  radio.
- A phone or computer with a browser, on the same Wi-Fi.
- For the dashboards: a Synology NAS with DSM 7.2 or newer, and a Mac with
  the release bundle (`stuffy_meter_fw1.10.0_hw3.2.3_hw4.1.4_mon1.3.1.tar.gz`).

## Power it on

Plug the monitor into the USB power supply. The start-up screen shows the
firmware version and checks the sensors. Then:

- a new monitor, or one that has no Wi-Fi settings yet, shows the **Wi-Fi
  setup** page with a QR code and the name of its own setup network,
  `StuffyMeter-xxxxxx`, and the LED blinks slowly;
- a monitor that already knows your Wi-Fi shows the readings.

The screen stays on all the time. You can have it dim after a while or turn
off at night (see the settings below). CO₂ takes a few minutes to settle;
the VOC index shows *warming up* for the first minute, and after that 100
means the room's usual air.

## Battery edition: the backup battery

A Battery edition monitor keeps running during a power cut, for about 2 to 3
days on a full cell. The USB edition has no battery: skip this part.

1. Set the slide switch on the right side to OFF and unplug USB.
2. Put a fingernail in the slot at the bottom of the left side, under the
   USB-C port, and lever the lid up a little, then do the same at the slot
   on the right side. Lift the lid straight up; don't tip it towards the
   front or back, where it sits close to the display board. Put the cell in
   with `+` to the right, towards the switch, lower the lid straight back
   down and press it until it clicks all round, set the switch to BAT ON
   and plug USB back in.

| Status bar | Meaning |
| --- | --- |
| bolt + battery | charging; temperature and humidity show amber, as the charger warms the board |
| green battery | full |
| battery with a percentage | power cut, running on the battery |
| red slash | no cell, or the switch is OFF |

ON keeps the backup ready. OFF disconnects the cell and stops charging, for
storage or shipping; on USB it does not interrupt the monitor. On the battery
the monitor saves power by itself: CO₂ every 30 s, a dimmer screen
(`bat_bright`), and Wi-Fi retries every 5 minutes while the router is down.
If the cell runs empty, the screen says so and the monitor sleeps until USB is
back, then starts again by itself.

## Connect it to Wi-Fi

**With a phone:**

1. Scan the QR code on the screen with the camera, or join the Wi-Fi network
   `StuffyMeter-xxxxxx` (it has no password).
2. The setup page opens by itself. If it does not, open
   `http://192.168.4.1/` in the browser.
3. Tap your network in the list and enter its password.
4. Choose an admin password (at least 6 characters, no `:`) and type it
   again. It protects the settings and updates; the user name is `admin`.
   Ticking **Skip** leaves the monitor without one, so anyone on your Wi-Fi
   can change its settings. Then tap **Connect**.
5. Once the monitor is online, the page shows its address, for example
   `http://stuffymeter-a1b2c3.local/` and `http://192.168.0.42/`. Switch the
   phone back to your home Wi-Fi and open one of them.

The setup network closes a minute after the monitor has connected.

**With a Mac and a USB-C data cable:** in the repository (see *Dashboards on
the NAS* for how to get it), run `./aq provision`. It lists the networks,
asks for the Wi-Fi password, an admin password and the time zone, then prints
the address. It also saves the address and the password in `.aq.env`, so the
other `./aq` commands find the monitor by themselves.

To move the monitor to another network later, hold the **BOOT** button (the
cap on top of the Battery edition's lid, the pad on the USB edition's lid, a
pin hole on the oldest USB edition lids) for 3 seconds and release it: the
setup network opens again.

## Open the dashboard

Open the address on any phone or computer on your Wi-Fi. If the `.local`
name does not open (some Android phones), use the IP address. The monitor
shows both on its *Device info* page: press BOOT until it appears.

| Page | What is on it |
| --- | --- |
| Dashboard | the readings, the air quality level, all four metric charts for the last hour, day and 7 days |
| Settings | everything you can change, in groups |
| Device | sensors, network, MQTT, and the CO₂ and temperature calibration |
| Firmware | the running version, updates |
| Logs | the device log, live |

**The admin password:** the browser asks for the user `admin` and the admin
password for settings, updates and logs; the readings stay visible to
everyone on your network. The phone setup and `./aq provision` both set it.
If you skipped it, set one under Settings > System > `admin_pass`: until
then anyone on your Wi-Fi can change the settings, and the dashboard warns
about it.

Then check the **time zone** under Settings > System > `tz`, a POSIX TZ
string: the default `CST-8` is Taiwan (UTC+8), `CET-1CEST,M3.5.0,M10.5.0/3`
is central Europe. The clock itself comes from the internet.

## Settings worth a look

| Setting | Default | What it does |
| --- | --- | --- |
| `altitude` | 0 m | your height above sea level; makes CO₂ more accurate |
| `temp_offset` | 4.0 °C | takes off the warmth of the board and the screen; calibrate it (below) |
| `bl_bright` | 50 % | screen brightness |
| `bl_dim_after`, `bl_dim` | 0 (never), 15 % | dim the screen to `bl_dim` after this many seconds without a button press, e.g. 300 |
| `night_start`, `night_end`, `night_bright` | -1 (off), 7, 0 % | night mode, e.g. 22 to 7 with the screen off; a press lights it for 30 s |
| `page_cycle` | 0 (off) | step through the screen pages every N seconds |
| `temp_f` | off | temperatures in °F |
| `co2_t1`, `co2_t2`, `co2_t3` | 800, 1200, 1600 ppm | where the level turns moderate, poor and bad |
| `alert` | on | blink the LED and show a red banner when the air is bad |
| `led_mode` | 1 | status LED: 0 off, 1 status and alerts, 2 alerts only |
| `device_name` | empty (uses hostname) | friendly room name (e.g. `Living Room`; supports UTF-8) shown in the dashboard title, Telegram alerts and Home Assistant |
| `lang` | `en` | language for the on-device screen, Telegram alerts and dashboard default (`en` or `zh-Hant`) |
| `hostname` | `stuffymeter-<id>` | the monitor's name on the network; takes effect after a restart |
| `mqtt_uri` | empty (off) | an MQTT broker for Home Assistant, which then finds the sensors by itself; see *Home Assistant (optional)* |
| `bat_bright`, `bat_screen_off` | 30 %, off | Battery edition, on battery: screen brightness, or the screen off until a button press |
| `ota_auto`, `ota_win_start`, `ota_win_end` | on, 2, 5 | install new firmware at night between these hours (local time); see *Firmware updates* |

Change them on the Settings page, or from the Mac:
`./aq config bl_bright=30 page_cycle=10` (`./aq config` alone lists them
all). The software guide has the complete list.

**Temperature.** The board and the screen warm the sensor a little, and
`temp_offset` takes that off again. For the best accuracy, let the monitor
run 1 to 2 hours in its final place with the case closed, put a good
thermometer next to it and enter its reading under Device > *Temperature
calibration*. Do it again after changing the brightness or the night mode a
lot.

**CO₂** calibrates itself when it sees fresh air about once a week, so air
the room now and then. Device > *CO₂ forced recalibration* does it at once,
after 3 minutes in fresh air outdoors or at an open window.

## Firmware updates

**Automatic updates** are on: the monitor looks for a new release on GitHub
and installs it by itself at night, between 02:00 and 05:00 local time (the
Battery edition only while on USB power). If a new version does not start
properly, the monitor goes back to the old one. A version that crashed is not
tried again; one that gave up because the network or its update check failed
(a router that restarts at night, say) is tried once more three days later.
To install a rolled-back version anyway, install it by hand (below).
Firmware > *Automatic updates* shows the next attempt, the last check and a
skipped version; turn it off or move the window there, or with
`./aq config ota_auto=false` or `./aq config ota_win_start=1 ota_win_end=4`.
A monitor on firmware 1.5 or older needs one update by hand (below) before
it updates itself.

To update right away, use Firmware > *Automatic updates* > *Check now*, then *Update now*. Or
use a release bundle:

Each release bundle has the new firmware in `firmware-dist/`, one folder per
board: `hw3.2/smart_aq-<version>.bin` for the USB edition (rev 3.2),
`hw4.1/smart_aq_hw4-<version>.bin` for the Battery edition (rev 4.1;
`hw4.0/` is for the never-built rev 4.0). The Firmware page names the right
one. A monitor refuses a file for the other edition; rev 4.0 and 4.1 would
take each other's, but only their own keeps the board's screen layout.

- **In the browser:** Firmware > *Upload firmware*, pick the `.bin` for your
  board (not the `-factory.bin` one) and tap *Upload and
  install*. The monitor restarts with the new version; if the new version
  does not start properly, the monitor goes back to the old one by itself.
- **From the Mac:** `./aq ota --bin firmware-dist/hw3.2/smart_aq-<version>.bin`
  (USB edition; `hw4.1/smart_aq_hw4-<version>.bin` for the Battery edition),
  or `./aq ota` to build the firmware for the monitor's board from the source
  and install it.

Wi-Fi and settings stay as they are.

## Dashboards on the NAS

Prometheus keeps the readings of every monitor for years, Grafana shows them,
and a small discovery service finds the monitors on your network by itself.
They run as containers on the NAS, set up once for the whole home.

![The Air quality dashboard in Grafana, with five rooms of demo data](img/home.png "The Air quality dashboard (demo data with five rooms)")

**Prepare the NAS (once):**

1. Package Center: install **Container Manager**.
2. Control Panel > Terminal & SNMP: enable the **SSH service**.
3. Use an account in the *administrators* group, and log in from the Mac
   once to accept the NAS's key: `ssh admin@192.168.0.10` (your user name
   and NAS address).

**Get the repository on the Mac.** `./aq` comes with the repository inside
the release bundle. Unpack the bundle and clone its git bundle, here for
the release this guide came with:

```sh
tar -xzf stuffy_meter_fw1.10.0_hw3.2.3_hw4.1.4_mon1.3.1.tar.gz
git clone stuffy_meter_fw1.10.0_hw3.2.3_hw4.1.4_mon1.3.1/stuffy-meter.git.bundle ~/stuffy-meter
cd ~/stuffy-meter
```

The NAS commands need nothing else on the Mac. Already have a clone from an
earlier release? Update it instead:
`git -C ~/stuffy-meter pull --rebase --autostash --tags <bundle folder>/stuffy-meter.git.bundle main`.
A clone from before the rename lives in `~/smart-aq`: rename it once with
`mv ~/smart-aq ~/stuffy-meter`, or keep it and use that path instead.

**Start the stack:**

```sh
./aq nas setup --host admin@192.168.0.10   # copy it to the NAS, make a Grafana password
./aq nas up                                # start it (sudo asks for your NAS password)
./aq nas open                              # Grafana in the browser
```

`setup` copies the stack to `/volume1/docker/smart-aq` and prints the Grafana
password once; `./aq nas password` shows it again.
Log in to Grafana as `admin` with it. The *Air quality* dashboard is the home
page, and *Monitors* shows the health of each monitor. Within a minute your
monitors appear; `./aq nas status` lists them with their room, state and
address.

**Name the rooms.** Without a name, a monitor shows up under its host name.
Edit `monitoring/targets/rooms.yml` in the repository, one line per monitor.
The id is the six characters after `stuffymeter-` (`smartaq-` before
firmware 1.2), also shown on the monitor's
*Device info* page:

```yaml
a1b2c3: Bedroom
d4e5f6: Living room
```

Then run `./aq nas push`; the dashboards use the new names within a minute.
Renaming a room later starts a new line in the charts, so name them early.

**Alerts.** Six are built in: a monitor offline for 5 minutes, CO₂ above
1600 ppm for 10 minutes, a sensor not responding, a monitor restarting again
and again, and for the Battery edition a monitor on battery for 3 minutes and
a battery below 20 %. To get them on your phone, tell Grafana where to send them:
Alerting > Contact points > *Add contact point* (Telegram, e-mail, LINE, ...),
test it, then Alerting > Notification policies and set the default policy to
that contact point.

**Good to know:**

- **A wall tablet or TV:** set `GRAFANA_ANONYMOUS=true` in the `.env` file
  of the stack folder on the NAS (`./aq nas ssh` opens a shell there), run
  `./aq nas up`, then open `http://<nas>:<port>/?kiosk&refresh=1m`.
- **Away from home:** do not forward Grafana's port on the router; use the
  NAS's VPN.
- **New releases:** pull the new bundle into the clone, then `./aq nas up`.
  The data, the password and Grafana's own settings stay on the NAS.
- **No SSH:** the stack also runs from Container Manager alone; the
  monitoring guide shows how.
- **Your own Prometheus:** every monitor serves
  `http://stuffymeter-<id>.local/metrics`.

## Home Assistant (optional)

The NAS can also run Home Assistant, with its own MQTT broker for the
monitors. Each monitor then appears in Home Assistant by itself; there is
nothing to set up per sensor. It is off by default, and Grafana and the
alerts work without it. It needs a 64-bit NAS with port 8123 free.

1. The stack runs, as above: `./aq nas up`.
2. `./aq nas ha enable` starts Home Assistant and the broker, and makes a
   random password for the broker.
3. `./aq nas open ha` opens Home Assistant: create your account and follow
   the onboarding.
4. `./aq nas mqtt` prints the broker settings and the command for the
   monitors.
5. In Home Assistant, Settings > Devices & services > *Add integration* >
   **MQTT**: broker `127.0.0.1` (Home Assistant runs on the NAS), then the
   port (1883), the user `stuffymeter` and the password from step 4.
6. Point each monitor at the broker with the command from step 4, for
   example:

   ```sh
   ./aq config stuffymeter-a1b2c3.local mqtt_uri=mqtt://192.168.0.10:1883 \
       mqtt_user=stuffymeter mqtt_pass=<password>
   ```

   It takes effect at once, without a restart. The monitor's Settings page
   (MQTT group) takes the same three settings.

Each monitor shows up as the device *Stuffy Meter a1b2c3* (its id or host
name) with CO₂, temperature, humidity, the VOC index, dew point and the air
quality level; on the Battery edition also the battery, USB power and charging.
Buttons restart the monitor or make it flash, and Wi-Fi signal, uptime and
battery voltage are under the diagnostics.

`./aq nas ha disable` stops Home Assistant and the broker; their data stays
on the NAS for the next `enable`. The monitoring guide has the details,
backups and updates (*Deploying on the NAS*, "Home Assistant").

## Button, LED and screen

| BOOT button | What happens |
| --- | --- |
| short press | next screen page |
| double press | back to the main page |
| hold 3 s, then release | opens the Wi-Fi setup network `StuffyMeter-xxxxxx` |
| hold 10 s | factory reset: erases Wi-Fi, settings and the history; the screen counts down first |

RST, the pin hole next to it, restarts the monitor; press it with a paper
clip.

| LED | Meaning |
| --- | --- |
| short blip every 3 s | all good |
| slow blink, once a second | connecting to Wi-Fi, or the setup network is open |
| fast blink | a sensor has a problem; the monitor is fixing it by itself |
| double blink | the air is bad |
| flicker | firmware update, or *Identify* from the dashboard |

The screen pages, in order: the main readings, CO₂ of the last hour, CO₂ of
the last 24 hours, temperature and humidity, the VOC index, and the device
info (address, Wi-Fi, firmware). A minute after the last press the screen
goes back to the main page. Colours: green good, yellow moderate, orange
poor, red bad.

## If something is wrong

| Problem | What to do |
| --- | --- |
| It does not join the Wi-Fi | Is it a 2.4 GHz network, and is the password right? Hold BOOT 3 s and set it up again. |
| `stuffymeter-xxxxxx.local` does not open | Use the IP address from the *Device info* page; check that the phone is on the same Wi-Fi (guest networks keep devices apart). |
| Forgot the admin password | Over USB, `./aq provision` sets a new one. Or factory reset (hold BOOT 10 s) and set it up again. |
| The screen stays black after plugging in | Check that the BOOT button is not stuck down (the monitor then starts in programming mode), then unplug and plug in again. |
| The temperature reads too high | Calibrate it (see *Settings worth a look*). |
| Battery edition: dark after a long power cut | The battery ran empty; it starts again by itself within a minute of USB coming back. |
| Battery edition: does not run from a new cell | Plug USB in once with the switch at BAT ON: the cell protection waits for the charger. |
| A monitor is missing in Grafana | `./aq nas status`; the monitor and the NAS must be on the same network (the discovery does not reach through guest Wi-Fi or other routers); `./aq nas logs discovery`. |
| Grafana panels say "No data" | Set the *Room* filter at the top to *All*; a new installation needs a few minutes. |

## Flash a new board

A board straight from the factory needs the firmware once, over USB-C:

- **With the toolchain** (a Mac with the repository): `./aq setup` once,
  then `./aq flash --board 3.2` for the USB edition or `--board 4.1` for the
  Battery edition, the revision printed on the PCB. The software guide walks
  through it (*Getting started*).
- **Without it:** write the factory image of your board at address 0 with
  esptool: `firmware-dist/hw3.2/smart_aq-1.10.0-factory.bin` for the USB
  edition, `firmware-dist/hw4.1/smart_aq_hw4-1.10.0-factory.bin` for the
  Battery edition. For example, in the unpacked bundle folder:

  ```sh
  python3 -m venv ~/esptool-env && ~/esptool-env/bin/pip install "esptool<5"
  ~/esptool-env/bin/python -m esptool --chip esp32c3 \
      write_flash 0x0 firmware-dist/hw4.1/smart_aq_hw4-1.10.0-factory.bin
  ```

  Browser flashers that take a merged image at offset 0 (ESP Web Tools,
  esptool-js) work as well.

If flashing fails, put the chip into programming mode by hand: hold BOOT,
press and release RST, release BOOT, and try again. Press RST afterwards to
start the new firmware, then connect it to Wi-Fi as above.

## More

The **software guide** has every setting, the web API, the MQTT topics and
how to build the firmware; the **monitoring guide** has the NAS deployment
in detail, Home Assistant, backups and every dashboard panel and alert
rule; the **hardware guide** of each edition has its board, its case and
how to print it.
