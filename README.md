# Automatic Christmas Tree Waterer (ESP32-C3 + ESPHome + Home Assistant)

A local-first, flood-safe automatic Christmas tree watering system built with an **ESP32-C3 Super Mini**, an **analog water level sensor**, a **5V DC relay module**, and a **12V submersible water pump**, integrated natively into **Home Assistant** with a custom dashboard and **Alexa** voice alerts.

All sensing, pump control, and anti-flood failsafes run **locally on the ESP32-C3**, so the system keeps working safely even if Wi-Fi or Home Assistant goes offline.

---

## Features

- **Anti-Corrosion Pulsed Sensing:** Powers the exposed-trace water sensor from `GPIO 3` for only `20 ms` every `1 s` (~2% duty cycle) instead of 24/7, dramatically extending sensor life.
- **One-Tap Empty/Full Calibration:** Built-in **Calibrate Empty (0%)** and **Calibrate Full (100%)** buttons save your dry/wet voltages in ESP32 flash (`restore_value: true`) and automatically handle either normal or inverted sensor polarity—no YAML edits or reflashing required.
- **Fast, Flood-Safe Pumping:**
  - Polls every **`300 ms`** while pumping to shut off immediately at the target water level.
  - Configurable **Max Pump Duration** (hard independent watchdog guarantees the relay can never stick ON).
  - **`10 s` settle cooldown** between bursts so water ripples settle cleanly.
  - **Dry-Reservoir / Fallen-Sensor Lockout:** If a pump cycle finishes without raising the level by at least `15%`, auto-watering locks out until you refill the reservoir and tap **Reset Fault Lockout**.
- **Home Assistant Dashboard:** Ready-to-use Lovelace dashboard (`ha-dashboard.yaml`) using 100% built-in cards—color-coded `0–100%` gauge, real ON/OFF toggle switches, one-tap calibration/read/reset buttons, live threshold sliders, conditional red fault banner, and 48-hour history graph.
- **Alexa Voice Notifications:** Announces when the tree is being watered, when the reservoir needs refilling (with an 8:05 AM overnight catch-up reminder), and if the ESP32 goes offline for 10+ minutes—respecting **8:00 AM – 9:00 PM** quiet hours.

---

## Parts List (BOM)

| Component | Key Specs | Link / Notes |
| :--- | :--- | :--- |
| **ESP32-C3 Super Mini** | 3.3V logic, 5V USB-C, Wi-Fi/BLE | Uses strapping-safe GPIOs (`GPIO 1`, `GPIO 3`, `GPIO 4`) |
| **Analog Water Level Sensor** | DC 3–5V, `<20 mA`, exposed parallel traces | [AliExpress](https://www.aliexpress.com/item/3256807999515146.html) — powered via `GPIO 3` only during reads |
| **12V Submersible Water Pump** | DC 5.5–12V, 3W mini submersible pump | [AliExpress](https://www.aliexpress.com/item/3256808377566430.html) — keep 12V wiring isolated from ESP32 `GND` |
| **5V DC Relay Module** | 5V coil, Active-HIGH, COM / NO / NC | [AliExpress](https://www.aliexpress.com/item/3256811444493568.html) — pump wired through **NO** (Normally Open) |
| **5V USB Power Supply** | 5V 2A+ | Powers the ESP32-C3 and 5V relay coil |
| **Silicone Tubing** | Sized to pump outlet | Mount outlet **above** max water line (air gap) |

---

## Pinout & Wiring Diagram

```text
                        ┌─────────────────────────┐
                        │   ESP32-C3 Super Mini   │
                        │       (USB-C 5V)        │
                        │                         │
  Water Level Sensor    │                         │    5V Relay Module
  ┌────────────────┐    │                         │    ┌────────────────┐
  │  S (Signal) ───┼────┼── GPIO 1 (ADC1_CH1)     │    │                │
  │  + (VCC)    ───┼────┼── GPIO 3 (Switched 3.3V)│    │                │
  │  - (GND)    ───┼────┼── GND ──────────────────┼────┼── GND          │
  └────────────────┘    │                         │    │                │
                        │   GPIO 4 ───────────────┼────┼── IN           │
                        │   5V ───────────────────┼────┼── VCC          │
                        │   GPIO 8 (Onboard LED)  │    │                │
                        └─────────────────────────┘    │  [COM]  [NO]   │
                                                       └───┬──────┬─────┘
                                                           │      │
                          12V Supply (+) ──────────────────┘      │
                          12V Supply (-) ──────┐                  │
                                               │    ┌──────────┐  │
                                               └────┤ (-)  (+) ├──┘
                                                    │ 12V Pump │
                                                    └──────────┘
```

### Pin-by-Pin Table

| Component | Pin | Connects To | Notes |
| :--- | :--- | :--- | :--- |
| **Water Sensor** | `+` (VCC) | **ESP32 `GPIO 3`** | Pulsed ON for `20 ms` per read to prevent electrolysis/corrosion. |
| **Water Sensor** | `-` (GND) | **ESP32 `GND`** | Common ground. |
| **Water Sensor** | `S` (Signal) | **ESP32 `GPIO 1`** | `ADC1_CH1`, configured at `0db` attenuation (`0–0.95 V`) with 5-sample averaging. |
| **5V Relay** | `VCC` | **ESP32 `5V`** | Powers the 5V relay coil. |
| **5V Relay** | `GND` | **ESP32 `GND`** | Common ground with ESP32. |
| **5V Relay** | `IN` | **ESP32 `GPIO 4`** | Non-strapping GPIO, Active-HIGH (`inverted: false`, `restore_mode: ALWAYS_OFF`). |
| **12V Pump** | `+` (Red) | **Relay `NO`** | Normally Open ensures pump stays OFF on power loss. |
| **12V Supply** | `+` | **Relay `COM`** | Keep 12V circuit isolated from ESP32 `GND`. |
| **12V Pump** | `-` (Black) | **12V Supply `-`** | Optional: add a `1N4007` flyback diode across pump leads (stripe to `+`). |

---

## Real-World Lessons Learned & Hardware Gotchas

A few practical issues we hit and solved during this build that may save you hours:

1. **ESP32-C3 Super Mini Wi-Fi `Auth Expired` Bug:**
   Many ESP32-C3 Super Mini boards fail Wi-Fi authentication (`reason='Auth Expired'`) at default `20 dBm` TX power (and even at `13 dBm`) due to their tiny ceramic antenna impedance. Setting `output_power: 8.5dB`, `power_save_mode: none`, and a `manual_ip` static IP made Wi-Fi rock-solid (`0%` packet loss, `~10–15 ms` latency).
2. **Active-HIGH vs. Active-LOW Relay Polarity:**
   If the pump turns on immediately at boot while Home Assistant shows `OFF`, check two things: make sure the pump is wired to **`NO`** (not `NC`), and flip `inverted: false` / `true` on `GPIO 4` in `christmas-tree-waterer.yaml`.
3. **Low-Voltage / Inverted Analog Water Sensor Output:**
   With low-mineral tap water at `3.3 V`, our sensor read `~0.124 V` dry and `~0.038 V` submerged (inverted and small swing). Switching the ESP32-C3 ADC to **`attenuation: 0db`** (high-sensitivity `0–0.95 V` range) with `samples: 5` and a two-button **`Calibrate Empty (0%)` / `Calibrate Full (100%)`** routine turned that into a clean, repeatable `0–100%` gauge.
4. **Fast 12V Pump Overflow & Siphoning:**
   - A 12V pump moves a lot of water quickly—keep **Max Pump Duration** short (`4–8 s`) with a `10 s` settle cooldown, and calibrate **Full (100%)** at least 1 inch below the stand rim.
   - **Prevent siphoning:** Keep the water reservoir lower than the tree stand rim, and mount the outlet tube **above** the max water line (air gap) or add an anti-siphon pinhole inside the reservoir above the water line.
   - Seal the top SMD components/pins of the water sensor with hot glue or silicone so splashes don't short them.
5. **Alexa Do Not Disturb (DND):**
   On Echo Show devices with Do Not Disturb enabled, Home Assistant's `announce` notify entity is silently dropped, while the **`speak`** notify entity (`notify.<device>`) still speaks reliably.

---

## Quick Start

### 1. Configure Wi-Fi & Static IP
1. Copy `secrets.yaml.example` to `secrets.yaml` and fill in your 2.4 GHz Wi-Fi credentials.
2. In `christmas-tree-waterer.yaml`, update `manual_ip` (`static_ip`, `gateway`, `subnet`, `dns1`) to match your local network (or remove `manual_ip` to use DHCP).

### 2. Flash the ESP32-C3 Super Mini
Using ESPHome CLI (or via the Home Assistant ESPHome Add-on):
```bash
esphome run christmas-tree-waterer.yaml
```
*(If the Super Mini doesn't enter flash mode automatically, hold **BOOT**, tap **RESET**, then release **BOOT**.)*

### 3. Add to Home Assistant
- Go to **Settings → Devices & Services** — **Christmas Tree Waterer** will auto-discover (or add the **ESPHome** integration with your static IP, port `6053`).
- **Dashboard:** Create a new dashboard (**Settings → Dashboards → + Add Dashboard**), open **Edit → Raw configuration editor**, and paste `ha-dashboard.yaml`.
- **Alexa Alerts:** Create a new automation in YAML from `home-assistant-automation.yaml` and replace `notify.dgooding_s_echo_show_5_2nd_gen` with your Echo's `speak` notify entity.

### 4. Calibrate (2 Taps, No Reflashing)
1. Turn **Auto Watering** `OFF`.
2. Hold the sensor dry (or at your empty level) and tap **Calibrate Empty (0%)**.
3. Submerge the sensor to your desired full water line (1"+ below the rim) and tap **Calibrate Full (100%)**.
4. Adjust **Start Pumping Below** (e.g., `25%`), **Stop Pumping Above** (e.g., `65%`), and **Max Pump Duration** (e.g., `4–8 s`).
5. Turn **Auto Watering** `ON` and verify one complete fill cycle.

---

## Repository Files

- `christmas-tree-waterer.yaml` — Complete ESPHome firmware configuration for ESP32-C3 Super Mini.
- `ha-dashboard.yaml` — Home Assistant Lovelace dashboard (100% built-in cards).
- `home-assistant-automation.yaml` — Home Assistant Alexa voice alert automation (watering, empty reservoir, 8:05 AM reminder, offline alert).
- `secrets.yaml.example` — Wi-Fi credentials template (copy to `secrets.yaml`; ignored by git).
- `.gitignore` — Excludes `secrets.yaml` and `.esphome/` build artifacts.
