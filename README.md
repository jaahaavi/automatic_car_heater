# Automatic Car Heater Timer

<img src="https://raw.githubusercontent.com/jaahaavi/automatic_car_heater/main/docs/logo.png" alt="Automatic car heater" width="700">

A Home Assistant **custom integration** + **Lovelace card** that turns a car
(block/cabin) heater on ahead of your leaving time, with the heating duration
scaled to the outside temperature.

The integration runs all logic **server-side**, so the heater switches on at the
right time whether or not any dashboard is open. The card is only the UI.

---

## Features

- Configured at setup: **outside temperature sensor** + **heater switch**.
- Optional parameters (with defaults): **min temp** `+5 °C`, **max temp** `-20 °C`,
  **min time** `30 min`, **max time** `120 min`, plus an **off delay** `15 min`.
- Card elements:
  - **Status** — heating / idle (plus outside temp and computed duration).
  - **Next ready** and **heating starts** times.
  - **Manual heating** — heat now for 2 hours, then auto-off.
  - **Configure leaving time** — weekday selection (Mon–Sun), a "ready by" time,
    and an enable/disable toggle (turn off for holidays).

### Heating time vs. temperature

| Outside temp | Heating time |
|---|---|
| ≥ +5 °C | Off — no heating needed |
| just below +5 °C | 30 min (min time) |
| 0 °C | 48 min |
| −10 °C | 84 min |
| ≤ −20 °C | 120 min (max time, capped) |

At or above `min_temp` (+5 °C) scheduled heating is skipped entirely — it's warm
enough that block heating isn't needed. Below `min_temp` the time is interpolated
linearly:

```
duration = min_time + (max_time − min_time) × (min_temp − temp) / (min_temp − max_temp)
```

Below `max_temp` the time stays at `max_time`. If the temperature sensor is
unavailable, the maximum time is used (fail-safe). Manual heating always works
regardless of the outside temperature.

### Timing

- When the outside temperature is below `min_temp`, heating turns **on** at
  `ready_time − duration`. At or above `min_temp` it stays off.
- Heating stays **on** until `ready_time + off_delay` (default 15 min) so a late
  start doesn't let the car refreeze.
- **Manual heating** forces heating on for 2 hours regardless of the schedule and
  the outside temperature, and works even when the schedule is disabled.

---

## Installation

### Via HACS (recommended)

1. Open **HACS** in Home Assistant, search for **Automatic Car Heater Timer**, and open it.
2. Click **Download**, then **restart Home Assistant**.
3. Continue with **Set up the integration** below.

[![Open your Home Assistant instance and open a repository inside the Home Assistant Community Store.](https://my.home-assistant.io/badges/hacs_repository.svg)](https://my.home-assistant.io/redirect/hacs_repository/?owner=jaahaavi&repository=automatic_car_heater&category=integration)

The Lovelace card is bundled with the integration and **auto-registered as a
Lovelace resource** once you add an instance — you do not need to add a dashboard
resource manually. (In YAML-mode dashboards it is loaded via script injection
instead; add `/car_heater_frontend/car-heater-card.js` as a `module` resource in
your `lovelace:` config if you prefer.)

### Manual

Copy `custom_components/car_heater/` into your Home Assistant `config/custom_components/`
directory, so you end up with `config/custom_components/car_heater/manifest.json`,
then **restart Home Assistant**. The card is registered automatically as above.

### Set up the integration

Add it via **Settings → Devices & Services → Add Integration → "Automatic Car
Heater Timer"**. Pick the temperature sensor and the heater switch, adjust the
parameters if you like, and submit. Parameters can be changed later via the
integration's **Configure** button.

The integration creates these entities (prefix = `car_heater_<name>`, e.g.
`car_heater_garage`):

| Entity | Purpose |
|---|---|
| `binary_sensor.<prefix>_heating` | Status (carries all display data as attributes) |
| `sensor.<prefix>_next_ready` | Next ready-to-go time |
| `sensor.<prefix>_next_start` | Next heating start time |
| `switch.<prefix>_schedule` | Enable/disable the schedule (holiday toggle) |
| `switch.<prefix>_manual` | 2-hour manual heating |
| `time.<prefix>_ready_time` | "Ready by" time of day |
| `text.<prefix>_weekdays` | Selected weekdays (CSV, e.g. `mon,tue,wed,thu,fri`) |

### Add the card

Edit a dashboard → **Add card** → search **"Automatic Car Heater Timer"**. A
**visual editor** lets you pick the instance and an optional title. Or use YAML:

```yaml
type: custom:car-heater-card
# prefix: car_heater_garage   # optional — auto-detected if you have one instance
# name: Garage car heater     # optional title override
```

With a single instance the card auto-detects everything. For multiple cars, set
`prefix:` to the object-id prefix of the instance you want.

> The card is registered as a Lovelace resource when the integration starts, so
> it loads on every device (including the phone app). After first install, do one
> full refresh per device (close all HA tabs / restart the app) so the new
> resource is picked up. Remove any old manual resource pointing at
> `/local/car-heater-card.js` — that path is no longer used.

---

## Notes

- The heater is driven with `homeassistant.turn_on` / `homeassistant.turn_off`,
  so a `switch` or an `input_boolean` both work as the output.
- Runtime state (weekdays, ready time, schedule toggle, active manual heating) is
  persisted and survives restarts.
- The integration re-evaluates every 30 seconds and immediately on temperature or
  switch changes.
- Multiple cars: add the integration once per car (each gets its own entities and
  card).

---

## License

Released under the [MIT License](LICENSE).
