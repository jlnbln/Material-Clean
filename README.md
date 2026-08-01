# Material Clean — Home Assistant Dashboard

A clean, opinionated Home Assistant dashboard built around `custom:button-card` templates. It features a fixed sidebar navigation, animated weather hero cards, a climate switcher, security score, media player, room overview, and device cards — all wrapped in a custom theme with full light/dark mode support.

---

## Table of Contents

- [Prerequisites](#prerequisites)
- [1. Install HACS & Custom Cards and Integrations](#1-install-hacs--custom-cards-and-integrations)
- [2. Install the Theme](#2-install-the-theme)
- [3. Add the Weather Background Resource](#3-add-the-weather-background-resource)
- [4. Copy Image Resources](#4-copy-image-resources)
- [5. Add Helper Configuration](#5-add-helper-configuration)
- [6. Add the Automations](#6-add-the-automations)
- [7. Add the Dashboard](#7-add-the-dashboard)
- [8. Customize Entity IDs](#8-customize-entity-ids)
- [9. Set Up Labels & Areas](#9-set-up-labels--areas)
- [Debug Mode](#debug-mode)

---

## Prerequisites

- Home Assistant (2024.1 or later recommended)
- [HACS](https://hacs.xyz/) installed
- Basic familiarity with the HA file editor or SSH access

---

## 1. Install HACS & Custom Cards and Integrations

### Frontend cards

Install all of the following via HACS → Frontend:

| Card | Purpose |
|---|---|
| **Button Card** (`custom:button-card`) | Core card — almost everything uses this |
| **Auto Entities** (`custom:auto-entities`) | Dynamically populates light lists and favorites by label/area |
| **Layout Card** (`custom:layout-card`) | Used for the main two-column grid layout |
| **Mini Graph Card** (`custom:mini-graph-card`) | Temperature graph in the Climate hero |
| **Swipe-Card** (`custom:swipe-card`) | Swipe card for media player in room popups. |
| **my-cards** (`custom:my-slider-v2`) | Brightness slider in the light list — see note below |
| **Card Mod** | CSS styling applied by the theme |
| **Kiosk Mode** | Hides the HA header and sidebar in non-debug mode |
| **Bubble Card** | Room popups and climate cards in room detail views |

> **my-cards** is not in the default HACS catalogue. You need to add it as a custom repository first:
> 1. In HACS, click the three-dot menu → **Custom repositories**.
> 2. Enter `https://github.com/AnthonMS/my-cards` and set the category to **Frontend**.
> 3. Click **Add**, then find and install **my-cards** from the HACS Frontend list.

After installing all cards, **reload your browser** (or restart HA).

### Integrations

Install the following via HACS → Integrations, then restart Home Assistant:

| Integration | Purpose |
|---|---|
| **Spook** | Extends HA with additional services used by the notification automations |

After installing Spook, restart Home Assistant to activate it.

---

## 2. Install the Theme

1. Copy `material-clean.yaml` to your HA `themes/` directory.  
   If the directory does not exist, create it first, then add this to your `configuration.yaml`:

   ```yaml
   frontend:
     themes: !include_dir_merge_named themes/
   ```

2. Restart Home Assistant.

3. The theme requires the **Open Sans** font. Add it as a dashboard resource before selecting the theme:

   - Go to [fonts.google.com/specimen/Open+Sans](https://fonts.google.com/specimen/Open+Sans), click **Get font → Get embed code**, select **@import**, and copy the `url(...)` value — it looks like:
     ```
     https://fonts.googleapis.com/css2?family=Open+Sans:ital,wght@0,300..800;1,300..800&display=swap
     ```
   - In Home Assistant, go to **Settings → Dashboards → (three-dot menu) → Resources** and click **Add Resource**.
   - Paste the full Google Fonts URL and set the resource type to **Stylesheet**.
   - Reload the browser.

4. Go to **Profile → Theme** and select **Material Clean**.

---

## 3. Add the Weather Background Resource

The weather hero card uses a custom web component (`weather-bg`) to render animated weather backgrounds.

1. The file `www/weather-bg.min.js` is already included in this repository. Copy the entire `www/` folder to your HA `config/www/` directory.

2. Go to **Settings → Dashboards → Resources** (top-right three-dot menu) and add:

   | URL | Resource type |
   |---|---|
   | `/local/weather-bg.min.js?v=0.1.0` | JavaScript module |

3. Also copy `www/cloud.png` — the weather component uses it for cloud layers. It must be reachable at `/local/cloud.png`.

---

## 4. Copy Image Resources

The dashboard references two image assets that must be placed in your HA `www/` directory:

| File | Referenced at | Used by |
|---|---|---|
| `www/images/material-player-idle.gif` | `/local/images/material-player-idle.gif` | Media player card — shown when player is idle |
| `www/images/weather/bg-*.svg` | `/local/weather/bg-*.svg` | Static weather background SVGs |

Copy the `www/images/` and folder into your HA `config/www/` directory so the paths above resolve correctly. Your `config/www/` folder should end up looking like this:

```
config/www/
├── weather-bg.min.js
├── cloud.png
├── images/
    └── material-player-idle.gif
    └── weather/
        ├── bg-clear-night.svg
        ├── bg-cloudy.svg
        ├── bg-lightning.svg
        ├── bg-partlycloudy.svg
        ├── bg-pouring.svg
        ├── bg-rainy.svg
        ├── bg-snowy.svg
        └── bg-sunny.svg
```

---

## 5. Add Helper Configuration

The dashboard relies on several helpers that must exist before loading it. The configuration files are already written in the `configuration/` folder.

### Add includes to `configuration.yaml`

Add the following lines to your `configuration.yaml`:

```yaml
input_boolean: !include configuration/input_boolean.yaml
input_select: !include configuration/input_select.yaml

template:
  - !include configuration/binary_sensor.yaml
  - !include configuration/sensor.yaml
  - !include configuration/sensor_alarm_score.yaml
```

> **Note:** If you already have a `template:` block in your `configuration.yaml`, merge the includes into it rather than adding a second `template:` key.

### Restart Home Assistant.

After restart, the following entities will be available:

#### `input_boolean`

| Entity | Purpose |
|---|---|
| `input_boolean.alarm_card` | Toggles the alarm card between compact and expanded view |
| `input_boolean.debug_material_clean` | Disables kiosk mode so the HA header and sidebar are visible — turn on while editing |
| `input_boolean.mc_navigationbar` | Tracks the collapsed/expanded state of the sidebar navigation |

#### `input_select`

| Entity | Options | Purpose |
|---|---|---|
| `input_select.climate_switcher` | Auto / Heat / Off | Controls the HVAC mode selector on the climate card |

#### Template Binary Sensors

| Entity | Logic |
|---|---|
| `binary_sensor.batteries_low` | `true` when any battery sensor drops below 5% |

#### Template Sensors

| Entity | Logic |
|---|---|
| `sensor.lights_on_count` | Count of all `light` entities currently `on` |
| `sensor.windows_open_count` | Count of all `binary_sensor` entities with `device_class: window` that are `on` (open) |
| `sensor.security_score` | Score 0–100 based on alarms armed, windows closed, doors locked, and cameras online |

---

## 6. Add the Automations

The `automation/climate_switcher_sync.yaml` file keeps `input_select.climate_switcher` in sync with your actual climate entity bidirectionally.

Add this to your `configuration.yaml`:

```yaml
automation: !include_dir_merge_list automation/
```

Or, if you manage automations through the UI, manually create two automations matching the logic in `automation/climate_switcher_sync.yaml`.

Before activating, **replace `climate.your_entity`** in the file with your actual climate entity ID.

---

## 7. Add the Dashboard

1. In Home Assistant, go to **Settings → Dashboards → Add Dashboard**.
2. Give it a name (e.g. *Material Clean*) and choose any icon.
3. Open the new dashboard, click the **three-dot menu → Edit Dashboard → Raw Configuration Editor**.
4. Delete everything in the editor and paste the full contents of `dashboard.yaml`.
5. Click **Save**.

---

## 8. Customize Entity IDs

The dashboard ships with my entities or example entity IDs. Replace each one with your actual entities.

### In `dashboard.yaml`

Go through each card and replace the entities with your own. Here are some examples and their explanation: 

| Placeholder / Example | What to replace it with | Where it appears |
|---|---|---|
| `sensor.hue_motion_sensor_1_temperature` | Your temperature sensor entity ID | `climate_hero` variable, all `room_card` instances |
| `media_player.spotify_julian` | Your media player entity ID | `music_player_hero` template |
| `alarm_control_panel.security_system` | Your alarm panel entity ID | `alarm_card_switcher` template |
| `light.living_room` | Your living room light group | `room_card` for Living Room |
| `light.bedroom` | Your bedroom light group | `room_card` for Bedroom |
| `light.office` | Your office light group | `room_card` for Office |
| `light.kitchen` | Your kitchen light group | `room_card` for Kitchen |
| `light.bathroom` | Your bathroom light group | `room_card` for Bathroom |
| `light.corridor` | Your corridor/hallway light group | `room_card` for Corridor |
| `binary_sensor.bed_room_window_door_sensor_contact` | Your bedroom window sensor | `room_card` for Living Room & Bedroom |
| `binary_sensor.office_window_door_sensor_contact` | Your office window sensor | `room_card` for Office |
| `binary_sensor.kitchen_window_door_sensor_contact` | Your kitchen window sensor | `room_card` for Kitchen |
| `binary_sensor.bathroom_window_door_sensor_contact` | Your bathroom window sensor | `room_card` for Bathroom |
| `binary_sensor.dummy_window_living_room` | Your corridor/hallway window sensor | `room_card` for Corridor |
| `sensor.dummy_washing_machine_progress` | Your washing machine progress sensor (0–100) | `device_card_washing` template |
| `weather.your_weather_entity` | Your weather entity | `weather_hero` template (entity field where used) |

### In `automation/climate_switcher_sync.yaml`

| Placeholder | Replace with |
|---|---|
| `climate.your_entity` | Your actual climate/thermostat entity ID |

### Navigation bar items

The sidebar has five navigation items hardcoded to these paths:

| Label | Path |
|---|---|
| Home | `home` |
| Favourites | `favorites` |
| Security | `security` |
| Devices | `devices` |
| Automations | `automations` |

These must match the `url` slugs of your dashboard views. Rename or add views in the dashboard YAML accordingly.

---

## 9. Set Up Labels & Areas

### Labels

The dashboard uses `custom:auto-entities` with label filters to dynamically populate cards. You **must** create the following labels in **Settings → Labels** before the relevant cards will show any entities.

| Label | Used by | What to tag |
|---|---|---|
| `favorites` | Favorites section on the Home view and per-room favorite lists | Any entity you want to appear there — only shown when state is `on` |
| `no_dashboard` | Exclude filter on every `auto-entities` card | Any entity you want to hide from the dashboard without removing it from HA |
| `lighting` | Automations page — Lighting group | Automations that control lights |
| `security` | Automations page — Security group | Automations that control alarms, locks, or cameras |
| `notifications` | Automations page — Notifications group | Automations that send alerts or notifications |

> `no_dashboard` is a universal override — any entity tagged with it is excluded from every auto-entities list on the dashboard, regardless of other labels or areas.

### Areas

The room detail popups use `custom:auto-entities` with `area:` filters to automatically list all light entities assigned to a given area. You must create areas under **Settings → Areas & Zones** for each room of your home and assign your light (and other) devices to them.

Afterwards you need to update the area field on the auto-entities cards in the room pop-ups. 

Here is an overview of whats implemented right now:

| Area slug | Room | Auto-entities filter |
|---|---|---|
| `living_room` | Living Room | Lights in the Living Room popup |
| `bedroom` | Bedroom | Lights in the Bedroom popup |
| `office` | Office | Lights in the Office popup |
| `kitchen` | Kitchen | Lights in the Kitchen popup |
| `bathroom` | Bathroom | Lights in the Bathroom popup |
| `corridor` | Corridor | Lights in the Corridor popup |

The area **slug** (the ID HA generates from the name) must match exactly. HA typically lowercases and replaces spaces with underscores — so naming an area "Living Room" produces the slug `living_room`. If your area slugs differ, update the `area:` values in `dashboard.yaml` accordingly.

### Light Groups

The room overview cards (top row of the Home view) show a live count of lights on per room by reading the members of a light group. Create a **light group** for each room:

- Go to **Settings → Devices & Services → Helpers → Add Helper → Group → Light Group**, or add to `configuration.yaml`:

  ```yaml
  light:
    - platform: group
      name: Living Room
      entities:
        - light.bulb_1
        - light.bulb_2
  ```

The resulting entity ID (e.g. `light.living_room`) is what goes into the `light` variable of each `room_card` in `dashboard.yaml`.

---

## Debug Mode

By default, the dashboard runs in **kiosk mode** — the HA header and sidebar are hidden for a clean app-like look. Non-admin users always get kiosk mode regardless of this toggle.

To show the header and sidebar while editing:

1. Go to **Settings → Devices & Services → Helpers** and find `input_boolean.debug_material_clean`.
2. Toggle it **on**.

The navigation sidebar, header, and all card borders will become visible, making it easier to edit and navigate.

Toggle it back **off** when done to restore the clean look.

---

## Folder Structure

```
Material-Clean/
├── dashboard.yaml              # Full Lovelace dashboard (paste into Raw Config Editor)
├── material-clean.yaml         # HA theme file → copy to config/themes/
├── configuration/
│   ├── input_boolean.yaml      # input_boolean helpers
│   ├── input_select.yaml       # input_select helpers
│   ├── binary_sensor.yaml      # Template binary sensors
│   ├── sensor.yaml             # Template sensors
│   └── sensor_alarm_score.yaml # Security score template sensor
├── automation/
│   └── climate_switcher_sync.yaml  # Bidirectional climate ↔ input_select sync
└── www/
    ├── weather-bg.min.js       # Weather background web component → /local/
    ├── cloud.png               # Cloud sprite used by weather-bg → /local/
    ├── images/
        └── material-player-idle.gif
        └── weather/
            ├── bg-clear-night.svg
            ├── bg-cloudy.svg
            ├── bg-lightning.svg
            ├── bg-partlycloudy.svg
            ├── bg-pouring.svg
            ├── bg-rainy.svg
            ├── bg-snowy.svg
            └── bg-sunny.svg
```
