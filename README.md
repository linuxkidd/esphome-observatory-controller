# ESPHome Roll-Off Roof Observatory Controller

This is ESPHome firmware for the **Waveshare ESP32-S3-ETH-8DI-8RO**, a board
with an ESP32-S3, 8 digital inputs, 8 relays and W5500 Ethernet. It controls
the roof motor of a roll-off-roof astronomy observatory.

Features:

- The roof is opened and closed with two interlocked motor relays.
- Limit switches always cut motor power. They cannot be overridden, even in
  maintenance mode.
- **Maintenance mode** separates manual operation from automatic operation.
- The roof closes automatically when conditions become unsafe, or when the
  safety data stops arriving.
- Each move has a maximum travel time. If it runs out, the motor stops and a
  persistent fault is recorded.
- The roof can optionally close automatically on mains power loss.
- The controller can be used from Home Assistant (native API), MQTT and a
  built-in web UI.
- Six spare relays and five spare inputs are available for other equipment.

---

## Files

| File | Purpose |
|---|---|
| `obs1-control.yaml` | Configuration for one observatory. Copy it once per observatory and edit the settings at the top. |
| `.esp32-obs-control.yaml` | Shared configuration with all the logic. Every observatory file includes it. The leading dot hides it from the ESPHome dashboard, so it doesn't show up as a device. |

---

## Hardware

| Board I/O | Function |
|---|---|
| Relay 1 | Roof **open** motor |
| Relay 2 | Roof **close** motor |
| Relays 3–8 | General purpose (names set in config) |
| DI 1 (GPIO4) | **Fully Open** limit switch |
| DI 2 (GPIO5) | **Fully Closed** limit switch |
| DI 3 (GPIO6) | **Power Present** sense (mains power monitoring) |
| DI 4–8 (GPIO7–11) | General purpose inputs (names set in config) |
| GPIO0 (BOOT button) | Restarts the controller |
| GPIO46 | Buzzer (RTTTL) |
| GPIO38 | WS2812 RGB status LED |
| PCF85063 RTC (I²C) | Keeps the time without a network. Synced from Home Assistant. |
| W5500 | Ethernet. Wi-Fi is not used. |

The relays are driven through the board's TCA9554 I/O expander.

> **Recommended:** add a hardware interlock as well. Wire each motor relay's
> normally-closed contact in series with the opposite direction's coil or
> contactor. The firmware never energizes both directions, but a wiring-level
> interlock protects the motor against any firmware or relay fault.

---

## Adding it to ESPHome

Requires **ESPHome 2025.5.0 or newer**.

1. Copy `obs1-control.yaml` and `.esp32-obs-control.yaml` into your ESPHome
   configuration directory. For the Home Assistant add-on, that is
   `/config/esphome/`.
2. Add these entries to `secrets.yaml` in the same directory:

   ```yaml
   encryption_key: "<32-byte base64 key>"   # API and OTA encryption
   mqtt_broker: "192.168.1.10"
   mqtt_user: "esphome"
   mqtt_pass: "..."
   ```

   You can generate an encryption key on the
   [ESPHome API docs page](https://esphome.io/components/api.html) or with
   `openssl rand -base64 32`.
3. Edit the settings at the top of `obs1-control.yaml` (see
   [Configuration](#configuration)).
4. **First flash over USB.** Connect the board's USB-C port and run:

   ```sh
   esphome run obs1-control.yaml
   ```

   After the first flash, updates can be installed over the network.
5. In Home Assistant, the device is normally discovered automatically through
   the ESPHome integration. If it isn't, add it manually with the hostname
   `obs-<obsid>-controller.local` and the encryption key.

### Multiple observatories

Copy `obs1-control.yaml` to `obs2-control.yaml` and so on, and change `obsid`
in each copy. Every observatory includes the same
`.esp32-obs-control.yaml`, so a logic fix only has to be made once.

---

## Configuration

All settings live in the `substitutions:` block at the top of the
observatory file. Everything below the "Stop here, do not edit below" banner
is derived from those settings.

| Setting | Default | Description |
|---|---|---|
| `obsid` | `1` | Observatory number. It sets the device name and hostname `obs-<obsid>-controller`, the MQTT topic prefix `observatory/<obsid>`, and the friendly name `Obs <obsid> Roof Control`. |
| `close_on_power_loss` | `0` | `1` closes the roof automatically when Power Present (DI 3) goes off, and at boot if power is already missing. `0` turns this off. |
| `roof_max_travel_time` | `90s` | Longest time the motor may run before reaching a limit switch. If it runs out, the motor stops and a fault is set. Use a value somewhat longer than a normal full open or close. |
| `safety_timeout` | `"120"` | Seconds without a `safety/issafe` message before the controller treats conditions as **unsafe**. Set it several times longer than your safety publisher's interval. |
| `status_json_interval` | `15s` | How often the combined JSON snapshot is published to `<prefix>/status_json`. See [Combined JSON status](#combined-json-status). |
| `input_4_name` … `input_8_name` | `"DI 4"` … | Display names for the spare inputs. |
| `relay_3_name` … `relay_8_name` | `"Relay 3"` … | Display names for the spare relays. |

### Fixed timings in the shared config

| Value | Where | Purpose |
|---|---|---|
| 500 ms | `roof_motion` | Pause with both relays off before any move starts, so the motor stops and the relay contacts open |
| 50 ms | DI 1, DI 2 | Debounce for the limit switches (10 ms for the other inputs) |
| 15 s | `interval` | MQTT heartbeat, and repeated safety enforcement |
| 5 s | `interval` | How often the stale-safety watchdog checks |
| 2 s | `on_boot` | Wait for the inputs to settle before the power check at boot |

---

## Operation

### Motion control

Every request to move the roof goes through a single script,
`roof_request(dir, manual)`. That script applies the rules below and then
starts `roof_motion`. Whatever the source (MQTT, Home Assistant, the web UI,
the safety logic or the power-loss logic), the same rules apply.

`roof_motion` uses restart mode, so **the most recent command always wins.**

1. Both motor relays switch off.
2. After a 500 ms pause, the requested relay switches on, unless its target
   limit is already active.
3. The motor runs until the target limit switch activates or
   `roof_max_travel_time` runs out.
4. Both relays switch off. If time ran out, a fault is recorded.

Any new command, including **stop**, cancels the current move immediately,
even during the 500 ms pause. A request in the direction already moving is
ignored, so repeated commands do not stutter the motor.

### Limit switches (cannot be overridden)

The limit switches are enforced in four places, in every mode:

- An open request is refused while **Fully Open** is active, and a close
  request while **Fully Closed** is active.
- The limit is checked again just before the relay switches on.
- When a limit switch activates, it switches its relay off directly, without
  going through the motion logic.
- If anything tries to switch a relay on while its limit is active, the
  relay switches straight back off.

### Maintenance mode

**Maintenance Mode** decides which commands are accepted:

| | Maintenance ON | Maintenance OFF |
|---|---|---|
| **Manual** commands: Roof cover, Roof Open/Close switches, `<prefix>/roof/command` | Accepted. Safety and faults are **ignored**. | Ignored |
| **Automatic** commands: `roof/all/command`, safety close, power-loss close | Ignored | Accepted, subject to the safety and fault rules |
| **Stop**, from any source | Always accepted | Always accepted |
| **Limit switches** | Enforced | Enforced |

When automatic commands are accepted:

- **Open** requires a safe state and no fault.
- **Close** is blocked only by a close-timeout fault or a both-limits fault.

Turning maintenance mode on or off does **not** change a move that is already
running. Only commands sent after the switch are affected. When maintenance
mode is turned **off**, safety is checked immediately, and the roof closes if
conditions are unsafe.

Maintenance mode keeps its setting through a reboot.

### Safety

The controller subscribes to `safety/issafe` and expects a JSON payload:

```json
{"issafe": 1}
```

- `issafe` equal to `1` means **safe**. Anything else, including a missing
  key, means **unsafe**.
- If conditions are unsafe, maintenance mode is off and the roof is not fully
  closed, the roof closes. This check runs on every safety message and again
  every 15 s. A roof that was stopped part-way therefore closes again, and a
  publisher that only sends on change is still handled.
- **Stale data:** if no safety message arrives for `safety_timeout` seconds,
  conditions are treated as unsafe.
- **At boot**, conditions are assumed **safe**, so a reboot does not move an
  open roof. If no safety data arrives within `safety_timeout` after boot,
  the stale-data rule marks conditions unsafe and the roof closes.

### Faults

| Code | "Roof Fault" text | Cause | Blocks (outside maintenance mode) |
|---|---|---|---|
| 0 | `None` | — | — |
| 1 | `Open timeout` | Fully Open was not reached within `roof_max_travel_time` | Automatic open |
| 2 | `Close timeout` | Fully Closed was not reached within `roof_max_travel_time` | Automatic open and close |
| 3 | `Both limits active` | Fully Open and Fully Closed were active at the same time (sensor or wiring fault) | Automatic open and close |

A fault **survives reboots**. Clear it with the **Clear Roof Fault** button.
A both-limits fault stays set while both limits remain active, and clears
itself as soon as either limit switch releases (also checked at boot).

Maintenance mode ignores faults, but the limit switches still apply. With a
both-limits fault, neither direction can move until the switch problem is
fixed.

### Power loss

When `close_on_power_loss: 1` is set, the roof closes automatically if
Power Present (DI 3) goes off, or if power is already missing about 2 s after
boot. Maintenance mode suppresses this, as it does every automatic action.

### Relays 3–8

These are plain on/off relays. They always start **off** after a reboot, and
external automation is expected to set them again.

---

## Home Assistant entities

The friendly name (`Obs <obsid> Roof Control`) is added in front of each
entity name.

| Entity | Type | Notes |
|---|---|---|
| Roof | cover (garage) | Open, Closed, Opening, Closing, or 50 % when between the limits. Controls work only in maintenance mode. The position slider does nothing. |
| Roof Open / Roof Close | switch | Manual control, maintenance mode only. Turning either one off stops the roof. |
| Maintenance Mode | switch | See [Maintenance mode](#maintenance-mode) |
| Relay 3–8 | switch | Names from config |
| Fully Open / Fully Closed / Power Present | binary sensor | DI 1–3 |
| DI 4–8 | binary sensor | Names from config |
| Roof Fault | text sensor | See [Faults](#faults) |
| Safety | binary sensor (safety) | Effective safety state used by the roof logic, including the stale-data rule. Shows **Unsafe** (on) or **Safe** (off). |
| Last Safety Message | text sensor (timestamp) | UTC time the last `safety/issafe` message arrived. Unknown until the first message after boot, and only recorded once the clock is valid (Home Assistant time or the RTC). |
| Clear Roof Fault | button | |
| Restart | button | |
| RGB LED | light | |
| Status | binary sensor | Connection status |
| IP Address / DNS Address / MAC Address | text sensor | Diagnostic |
| Boot Button | binary sensor | Disabled by default |

### Safety sensor with attributes

ESPHome's native API cannot attach custom attributes to an entity, so the
controller exposes **Safety** and **Last Safety Message** as two entities.
To get one sensor with the reception time as attributes, add a template
sensor to Home Assistant's `configuration.yaml` (entity IDs shown for
`obsid: 1`; check yours under *Settings → Devices*):

```yaml
template:
  - sensor:
      - name: "Obs 1 Global Safety"
        unique_id: obs_1_global_safety
        icon: >-
          {{ 'mdi:shield-check' if is_state('binary_sensor.obs_1_roof_control_safety', 'off')
             else 'mdi:shield-alert' }}
        state: >-
          {% set s = states('binary_sensor.obs_1_roof_control_safety') %}
          {{ {'off': 'Safe', 'on': 'Unsafe'}.get(s, 'Unknown') }}
        attributes:
          last_received: "{{ states('sensor.obs_1_roof_control_last_safety_message') }}"
          seconds_since_last: >-
            {% set t = states('sensor.obs_1_roof_control_last_safety_message') | as_datetime %}
            {{ (now() - t).total_seconds() | int if t else none }}
```

`seconds_since_last` is recalculated at least once a minute (templates
using `now()` refresh every minute) and whenever either entity changes.

API action: `esphome.obs_<obsid>_controller_rtttl_play` with `song_str`
plays an RTTTL tune on the buzzer. Home Assistant names the action after the
device, with hyphens turned into underscores.

The web UI runs at `http://obs-<obsid>-controller.local/` and shows the same
entities. Neither the web UI nor MQTT requires authentication. Both are
meant for a trusted local network only.

---

## MQTT topics

Topics below use `<prefix>` = `observatory/<obsid>`, for example
`observatory/1`. MQTT discovery is **disabled**, because Home Assistant
uses the native API.

### Control

| Topic | Payload | Type | Notes |
|---|---|---|---|
| `roof/all/command` | `open` / `close` / `stop` | Automatic | Shared by all observatories. Ignored in maintenance mode (except `stop`). Open requires a safe state and no fault. |
| `<prefix>/roof/command` | `open` / `close` / `stop` | Manual | Accepted only in maintenance mode (except `stop`). |
| `safety/issafe` | `{"issafe": 1}` or `{"issafe": 0}` | Safety input | See [Safety](#safety) |
| `<prefix>/cover/roof/command` | `OPEN` / `CLOSE` / `STOP` | Manual | ESPHome's built-in cover command. Same rules as `<prefix>/roof/command`. |
| `<prefix>/switch/<name>/command` | `ON` / `OFF` | — | Built-in switch commands, e.g. `relay_3`, `maintenance_mode`. `roof_open` and `roof_close` are manual commands. |
| `<prefix>/button/clear_roof_fault/command` | `PRESS` | — | Clears the roof fault |
| `<prefix>/button/restart/command` | `PRESS` | — | Restarts the controller |

Payloads on the custom topics (`roof/all/command`, `<prefix>/roof/command`)
are **lowercase** and case-sensitive.

### Status and availability

| Topic | Payload | Retained |
|---|---|---|
| `<prefix>/status` | `online`: on connect, then every **15 s** (heartbeat) | yes |
| | `offline`: clean shutdown or reboot | yes |
| | `died`: Last Will, sent by the broker when the connection is lost without a clean shutdown | yes |

The heartbeat is retained, so a client that has just subscribed sees the
last value. To detect a controller that has hung without disconnecting,
also check how long it has been since the last `online`.

### State

ESPHome publishes each entity's state when it changes, on
`<prefix>/<component>/<name>/state`. `<name>` is the entity name in
lowercase with spaces replaced by underscores.

| Topic | Payload |
|---|---|
| `<prefix>/cover/roof/state` | `open` / `closed` / `opening` / `closing` |
| `<prefix>/cover/roof/position/state` | `0`–`100` (0 = closed, 50 = between limits, 100 = open) |
| `<prefix>/binary_sensor/fully_open/state` | `ON` / `OFF` |
| `<prefix>/binary_sensor/fully_closed/state` | `ON` / `OFF` |
| `<prefix>/binary_sensor/power_present/state` | `ON` / `OFF` |
| `<prefix>/binary_sensor/di_4/state` … `di_8` | `ON` / `OFF` (topic follows the configured name) |
| `<prefix>/switch/maintenance_mode/state` | `ON` / `OFF` |
| `<prefix>/switch/roof_open/state` | `ON` / `OFF` (open relay energized) |
| `<prefix>/switch/roof_close/state` | `ON` / `OFF` (close relay energized) |
| `<prefix>/switch/relay_3/state` … `relay_8` | `ON` / `OFF` (topic follows the configured name) |
| `<prefix>/text_sensor/roof_fault/state` | `None` / `Open timeout` / `Close timeout` / `Both limits active` |
| `<prefix>/binary_sensor/safety/state` | `ON` (unsafe) / `OFF` (safe) |
| `<prefix>/text_sensor/last_safety_message/state` | UTC time of the last safety message, e.g. `2026-11-28T18:52:00Z` |
| `<prefix>/text_sensor/ip_address/state` etc. | Network information |

### Combined JSON status

Every `status_json_interval` (default 15 s) the controller publishes a
retained snapshot of all inputs, relays and the roof cover on
`<prefix>/status_json`:

```json
{
  "inputs": [
    {"name": "Fully Open", "state": false},
    {"name": "Fully Closed", "state": true},
    {"name": "Power Present", "state": true},
    {"name": "DI 4", "state": false}
  ],
  "relays": [
    {"name": "Roof Open", "state": false},
    {"name": "Roof Close", "state": false},
    {"name": "Relay 3", "state": false}
  ],
  "cover": {"state": "closed", "position": 0, "operation": "idle"},
  "maintenance_mode": false,
  "safe": true,
  "roof_fault": 0
}
```

(DI 5–8 and relays 4–8 are left out above for brevity.) `inputs` and
`relays` are arrays indexed from 0, so `inputs[0]` is DI 1 and `relays[0]` is
relay 1; both always have 8 entries. `name` follows the configured
substitution. `relays[0]`/`relays[1]` are the actual open/close motor
relays. `cover.state` is `open` / `closed` / `partial`, `cover.position` is `0`–`100`, `cover.operation` is `idle` /
`opening` / `closing`. `roof_fault` uses the codes 0 = none, 1 = open
timeout, 2 = close timeout, 3 = both limits active.

The spare inputs and relays take their topic from the configured name. For
example, `relay_3_name: "Mount Power"` gives
`<prefix>/switch/mount_power/state` and `…/command`. To see every topic the
device actually uses:

```sh
mosquitto_sub -h <broker> -u <user> -P <pass> -t 'observatory/1/#' -v
```

---

## Logs

The motion and safety logic logs under the `roof` and `safety` tags. Watch
the logs with:

```sh
esphome logs obs1-control.yaml
```

The web UI also shows them. Messages explain every refused command, for
example *"Open blocked: conditions not safe"* or
*"Close (manual) ignored: maintenance mode is off"*.
