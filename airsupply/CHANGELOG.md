# Changelog

## 0.9.0

- Added OSCAR / SleepHQ data export (`GET /api/export?format=edf|csv|json`)
  with **Export EDF+ (OSCAR)**, **CSV**, and **JSON** links in the History tab.
- Polished Phone Bridge uploads: shows a clean **Synced via Phone Bridge**
  status for phone-uploaded machines without misleading Bluetooth pairing
  prompts, preserves logged data on empty uploads, sends SSE stop events when
  phone streaming ends, and exposes `leak_max`, `pressure_average`, and
  `pressure_peak` via MQTT.
- Updated the companion HACS Lovelace card with nightly/live stats and
  optional **Read now** / **Sync history** buttons.

## 0.8.0

- Replaced the C `libairmini` dependency with the pure-Rust `airsupply`
  protocol library (zero OpenSSL).
- Replaced the Elm UI with vendored htmx 4 (`4.0.2`) and server-rendered HTML.
- Added nightly therapy data & history (`GetLoggedData` + `GetHistory`), live
  streaming (`StartStream` + SSE), and 6 read-only MQTT action buttons per
  machine (`read_now`, `connect`, `disconnect`, `sync_history`, `start_stream`,
  `stop_stream`).
- Added the **Phone bridge** pairing flow (`POST /api/pair-client` +
  `POST /api/upload`) and an optional `8099/tcp` port mapping so the AirSupply
  Android app can upload therapy data directly over LAN or Tailscale.

## 0.6.1

- A Lovelace card, installable through HACS as a Dashboard repository: the
  last fourteen nights of therapy as bars against the four-hour mark. See the
  README in ananthb/airsupply.
- `only_owner: true` on the card shows it to the person the machine belongs
  to and nobody else.

## 0.5.0


- Connections are held open instead of made for each reading. The machine
  only accepts a connection for a while after it is powered on, so letting go
  between readings sometimes meant pressing the button on it to get back in.
- **While airsupply holds a machine, the ResMed app cannot connect to it.**
  Use **Disconnect** to hand it back; it stays disconnected until you press
  **Connect**, and the schedule leaves it alone meanwhile.
- Several machines are held at once. One Bluetooth adapter does all of them.
- Each machine gets a Connected sensor.

## 0.4.5


- Shorter messages, and none of them mention Bluetooth internals.

## 0.4.4

- The reading is in tabs — Therapy, Meters, Firmware, Clock, and Device for
  the machine's own details — instead of one long list of everything at once.
- Switching machines is the machine's name at the top, wherever you are.
  Adding one is the last entry in that menu.
- The Bluetooth address moved to the Device tab, along with the signal, both
  pairings, who the machine belongs to, and Forget.
- When a machine cannot be reached it says whether it is switched off, out of
  range, or being used by something else, rather than "see the log".

## 0.4.3


- A wind icon in the sidebar instead of a pair of lungs.
- The footer is the version and a link to the source, rather than two
  sentences about itself. Whether it is publishing to Home Assistant is said
  only when it is not.
- The activity log stays in its own box: reaching the bottom of it no longer
  scrolls the page, and it reads newest first so the line you opened it for is
  the one you can see.

## 0.4.2


- Really fixes the page breaking after an update with "the add-on is not
  answering". 0.4.1 asked your browser not to keep the old page, which does
  nothing for a browser that already had it; the page's address now carries
  the version, so an old one cannot be loaded against a new add-on.

## 0.4.1


- The page no longer breaks after an update with "the add-on is not
  answering". Your browser could keep the previous version's page and run it
  against the new one; a hard refresh used to be the cure and is no longer
  needed.
- The log no longer repeats "Carried 1 machine(s) over from the previous
  format" for ever.

## 0.4.0


- Several machines, each with its own pairing key and its own readings.
- Each machine belongs to one of your Home Assistant people, and becomes a
  device named for them with sensors for therapy hours, last used, status,
  therapy mode and the pressures in force. Published over MQTT, so install the
  Mosquitto broker add-on if you have not.
- Reads on a schedule instead of on a button. `read_every_minutes` sets how
  often; every read costs the phone app the machine for about ten seconds.
- Starts on boot.
- The page leads with the few things a reading is about; everything the machine
  said is one disclosure below.

## 0.3.3

- The PIN is needed once, as it always claimed. The key the machine hands back
  was being dropped, so every connection asked for the PIN again and the
  reading on start-up never ran.
- Two rows on the page no longer read "Software application identifier" with
  different values; each is named by the part of the machine it came from.

## 0.3.2

- No change you can see.

## 0.3.1

- Run meters read as hours and dates read as dates, rather than as the
  machine's own `PT2591392S`.

## 0.3.0

- A page instead of a lab notebook: the machine, what it is doing, and what it
  last read.

## 0.2.1

- The Bluetooth pairing stops failing with *Page Timeout* when pressed while
  the add-on is still scanning.

## 0.2.0

- Find, pair and read from a page in the sidebar.
