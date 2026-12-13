# Voron 2.4 (350mm) – System State & Agent Handoff Guide

> [!IMPORTANT]
> **For AI Agents & Developers:** This file serves as the definitive live status, network configuration, and hardware registry for this Voron 2.4 R2 build. Read this first when continuing work on this project from any machine.

---

## 1. Network & Access Credentials

| Service | Target / Value | Notes |
| :--- | :--- | :--- |
| **Voron Raspberry Pi 4** | `192.168.1.120` (`Voron.local`) | Fixed DHCP / Wi-Fi SSID `ast` |
| **SSH User & Password** | `admin` / `1234flan` | Password authentication enabled |
| **Mainsail Web UI** | [http://192.168.1.120](http://192.168.1.120) | Mainsail v2.19.0 running |
| **Parts Printer (Snapmaker U1)** | `192.168.1.80` | Fluidd / Klipper (used to print Voron parts) |

---

## 2. Hardware Registry & CAN-Bus Topology

```text
[Raspberry Pi 4]
  │
  ├── USB 2.0 ──> [BTT U2C v2.1] (CandleLight gs_usb @ 1,000,000 baud, 120R Jumper ON)
  │                     │
  │                     └── CAN Bus (can0, 1 Mbit/s) ──> [BTT EBB SB2209 RP2040 V1.0.1]
  │                                                           ├── UUID: c56c83111439
  │                                                           ├── Bootloader: Katapult (0x10000000)
  │                                                           ├── Firmware: Klipper v0.13.0-800
  │                                                           ├── CAN Pins: GPIO 4 (RX) / 5 (TX)
  │                                                           └── 120R Jumper: ON
  │
  ├── USB 2.0 ──> [BTT Octopus V1.1 / Pro] (serial: /dev/serial/by-id/usb-Klipper_stm32f446xx_0B002D000D50535556323420-if00)
  └── USB 3.0 ──> [USB Webcam] (Crowsnest stream on port 8080)
```

### Verified CANbus UUID
* **Toolhead Board (EBBCan):** `c56c83111439`
* **Configuration File:** [`klipper_config/ebb-sb2209.cfg`](klipper_config/ebb-sb2209.cfg) (included by `printer.cfg`)
* **Bench Test Status:** **100% Verified** on 18.10.2026. Handshake complete, 147 MCU commands loaded, ADXL345 streaming verified (`1554, 3552, -8886`), onboard NTC verified (`31.0 °C`), 0 bus errors.

---

## 3. Directory Mapping & Config Synchronization

The files in `klipper_config/` in this repository map directly to `/home/admin/printer_data/config/` on the live Raspberry Pi 4:

| Repo File | Live Target on Voron Pi | Purpose |
| :--- | :--- | :--- |
| `klipper_config/printer.cfg` | `/home/admin/printer_data/config/printer.cfg` | Primary Klipper configuration |
| `klipper_config/ebb-sb2209.cfg` | `/home/admin/printer_data/config/ebb-sb2209.cfg` | Toolhead CAN-bus configuration (`c56c83111439`) |
| `klipper_config/moonraker.conf` | `/home/admin/printer_data/config/moonraker.conf` | Moonraker API server settings |
| `klipper_config/crowsnest.conf` | `/home/admin/printer_data/config/crowsnest.conf` | Webcam streaming configuration |
| `klipper_config/sonar.conf` | `/home/admin/printer_data/config/sonar.conf` | Sonar keepalive daemon |
| `klipper_config/printer-backup-before-canbus.cfg` | `/home/admin/printer_data/config/printer-backup-before-canbus.cfg` | Pre-CAN baseline backup |

### Deploying Changes to the Live Pi
To push updated configs from this repo to the live printer:
```bash
rsync -avz ./klipper_config/ admin@192.168.1.120:~/printer_data/config/
ssh admin@192.168.1.120 "sudo systemctl restart klipper"
```

---

## 4. SD Card & Disaster Recovery Procedure

If the Raspberry Pi 4 SD card is lost or corrupted, full recovery takes under 10 minutes:

1. **Flash OS:** Use Raspberry Pi Imager to flash official **MainsailOS (64-bit)** onto any micro-SD card.
2. **Configure Wi-Fi & Credentials:**
   * User: `admin`, Password: `1234flan`
   * Wi-Fi SSID: `ast`
3. **Configure CAN-Bus Interface:**
   Create `/etc/network/interfaces.d/can0` on the Pi:
   ```text
   allow-hotplug can0
   iface can0 can static
       bitrate 1000000
       up ip link set can0 txqueuelen 1024
   ```
4. **Restore Configs:**
   Clone this repo and sync `klipper_config/*` into `~/printer_data/config/`.
5. **Restart Klipper:** Everything connects automatically using UUID `c56c83111439`.

---

## 5. Current Project Status & Next Steps

*Last updated: 2026-12-13*

### Immediate Task (In Progress on Snapmaker U1 / Desktop)
* **Print `RSP-200-24` Terminal Cover + Compact 2× `WAGO 221-415` Mount:**
  * **Terminal Cover:** Safety cover over the MeanWell `RSP-200-24` AC/DC screw terminals.
  * **WAGO Mount:** Note that stock Voron `wago_221-415_mount_3by5.stl` is **`126.8 × 23.0 mm`** and spans across **two** parallel DIN rails (`23 mm` rail length). Since free DIN rail length near the PSU is limited (`< 3 cm`), print either a **compact stacked/vertical 2× WAGO 221-415 single-rail mount** (`~15–20 mm` along rail), a **2020-extrusion M3 mount**, or a **deck-plate mount** near the `24V` (`+V`/`-V`) end of the PSU (away from `AC/L`/`AC/N`).

### Completed & Verified
* [x] **Motion System & Kinematics:** 100% printed and assembled (CNC A/B drives, CNC XY-joints, GE5C Z-joints, SBFI front idlers, BZI top idlers, CNC Tap V2).
* [x] **Frame Squaring, 4× Z-Drives (`Z0–Z3`) & Z Rail Prep/Install (2026-12-04 – 2026-12-08):**
  * **Skirts Removed & Frame Squared (2026-12-04):** Removed existing bottom skirts and the taller rubber-mounted Noctua mainboard fan shroud for clean access; squared bare 2020 frame with an aluminum square and torqued `M5` blind joints dry to **`4.0 N·m`** *(re-check at `4.0 N·m` after ~10–20 h of printing/heat-soaking)*.
  * **4× Z-Drives (`Z0–Z3`) Rebuilt & Mounted (2026-12-04 – 2026-12-08):**
    * Installed `2× A` (`Z0` Front Left, `Z2` Rear Right) and `2× B` (`Z1` Rear Left, `Z3` Front Right) using the new **`4× LDO-42STHZ48-2004AC` (`1.8°`)** steppers (`0.9°` `LDO-42STH48-2004MAH(VRN)` kept for A/B).
    * Built with **new TriangleLab gears & pulleys** (`16T` 6 mm on motors set via `pulley_jig` / `10.7 mm`, `20T` 9 mm wide on `5×60` shafts at `33 mm` ±0.5 mm, `80T` with `M5` grub screws at `1.1 N·m`, all with blue Loctite 243 and one set screw on D-cut), `3× 625` bearings (`5×16×5 mm`) + `4× M5×10×1` DIN 988 shims per shaft, and `188-2GT` loop belts tensioned via cam levers (`1.5–2.0 N·m` on `M5×40`/`M5×10` into ABS/ASA; `0.4–0.6 N·m` on `M3×40`/`M3×8`; `0.6–0.9 N·m` on `3× M3×8` motor mount; `~1.5 N·m` on rubber feet). Old LDO motors & pulleys kept as spares.
    * Reused existing LDO `Z0–Z3` cables and **multimeter-verified all 4 (`Z0–Z3`)** at the unplugged 4-pin Octopus plugs (`~2.2–2.5 Ω` across `1↔2` & `3↔4`, `OL` cross-coil, wiggle test passed); plugged into Octopus on `2026-12-09` (`Z0`→`MOTOR2_1`, `Z1`→`MOTOR3`, `Z2`→`MOTOR4`, `Z3`→`MOTOR7`, TMC2209 drivers + heatsinks verified).
  * **Linear Rails Prepped & Z Rail Mounting (2026-12-06 – 2026-12-09):**
    * Degreased rails with IPA + indirect cold ultrasonic bath (`3–6 min`, heater OFF) on plastic dummy rails.
    * Sorted `6× new MGN9H`: **2 smoothest** selected/marked for **Y**, remaining **4× `MGN9H`** packed with **Motorex Fett 190 EP** (`KP2K-30`, particle-free) for **Z** (`~3 mm` bottom gap, `M3×8` alternating holes center-outward; resolved hole clicking on mounted rear Z rails by loosening/re-centering `M3 T-nuts` at **`~0.8–1.0 N·m`**). All 4 Z carriages secured/taped (`2026-12-09`); only the closed-loop `188-2GT` Z-drive belts are currently installed (open vertical Z belts pending gantry install).
    * **Lubricant policy:** Never mix **Motorex 190 EP** (lithium soap) and **Super Lube `21030`** (silica + PTFE) inside the same rail; keeping `Z` (`4× MGN9H`) on Motorex 190 EP, and using **Super Lube `21030`** on **`X` (`MGN12H`)** for lighter high-acceleration glide.
* [x] **Open Bay Wiring & First Live Bench Power-On Check (2026-12-09):**
  * **Jumpers & Hardware Verified:** Removed **`USB-PWR` (`J68` / `V_BUS USBC`)** jumper on BTT Octopus v1.1; verified **`USB_5V`** absent and **`CAN-120R`** installed on **EBB SB2209 RP2040 V1.0.1** (`4-way DIP` noted at `1,2,3=ON, 4=OFF`, unused since NTC on `TH0`; blue square heatsink documented for back of TMC2209, `1–2 mm` clear of `E0` solder pins).
  * **Octopus v1.1 Fan Header Reference Verified (from BTT Manual/Pinout):** White headers `J50–J55` (`FAN0–FAN5`) have **`+` TOP / `-` BOTTOM**; jumper blocks `J58–J63` directly above have **Top = `5V` (Red)**, **Middle = `12V` (Yellow)**, **Bottom = `24V` (Blue)**.
  * **Connected:** `Z0–Z3` (`MOTOR2_1`, `MOTOR3`, `MOTOR4`, `MOTOR7`), `BED_OUT` (`PA1`) → Omron SSR (`3+`/`4-`, `0.4 N·m`), Bed Thermistor → `TB` (`PF3`, `6.2 kΩ` measured in-circuit), parallel under-bed fans (2 fans on 1 plug) → **`FAN2` (`PD12` / `J52`)** with jumper **`J60` currently set to `24V` (bottom/blue)** *(⚠️ **DO NOT power `FAN2` yet** — remove cover once printer sits upright to confirm fan sticker voltage `24V` vs `12V`/`5V` first!)*, CAN umbilical `24V`/`GND` on WAGO Port 5 (`XT30(2+2)` multimeter-checked: `< 1 Ω` on `VIN` outer & `GND` middle, `~626 Ω` cross-rail PSU caps/bleeder, `~60 Ω` bus termination), U2C ↔ RPi 4 (`USB 2.0`), Octopus ↔ RPi 4 (`USB 2.0`), `RS-25-5` `5V` → RPi 4 USB-C, `icSpring` webcam → RPi 4 USB 3.0, and Swiss `230V` `3G 0.75 mm²` mains plug crimped (`HSC8 6-6A`, `0.75 mm²` ferrules, `L` Brown / `N` Blue / `PE` Yellow-Green).
  * **First Live Power-On Results (`2026-12-09`, `192.168.1.120`):**
    * **Raspberry Pi 4 (`MainsailOS 2.2.2`, `Klipper v0.13.0-800-g9cb99754c`):** Booted cleanly (`40.4–43.3 °C`, **`throttled: {'bits': 0, 'flags': []}`** — zero undervoltage on `RS-25-5`).
    * **BTT Octopus v1.1 (`1d50:614e`):** Connected cleanly (`/dev/serial/by-id/usb-Klipper_stm32f446xx_0B002D000D50535556323420-if00`, **`Loaded MCU 'mcu' 118 commands`**, `Octopus: 24.8–25.3 °C`).
    * **BTT U2C v2.1 (`1d50:606f`) & `EBBCan` (`c56c83111439`):** After swapping `CAN_H`/`CAN_L` polarity at U2C, **`EBBCan` connected cleanly on `can0` @ `1,000,000` baud** (`bus_state=active`, `rx_error=0`, `tx_error=0`, `bytes_retransmit=0`, `EBB_NTC: 31.5–31.6 °C`; note `/machine/system_info` reported `can0` `tx_queue_len: 128` — update to `1024` in `/etc/network/interfaces.d/can0`).
    * **`icSpring` Webcam (`32e6:9221`):** Detected on RPi 4 USB; Crowsnest snapshot returned **`HTTP 200 OK`** (`640×480` JPEG verified).
    * **Sensors & Expected Shutdown:** `heater_bed` (`TB`/`PF3`) read **`22.7–22.8 °C`**; `chamber` (`T3`/`PF7`) read **`-70.7` to `-76.0 °C`** (unplugged); `extruder` (`TH0`/`EBBCan:gpio27`) read **`-29.2` to `-30.5 °C`** (Revo hotend thermistor not yet plugged into `TH0`), triggering expected `ADC out of range` shutdown before motor/fan tests. Powered off for daytime break.
* [x] **`Z0–Z3` Drive Verification & Revo Thermistor Inspection (`2026-12-10`):**
  * **Temporary Bench Test Config (`READY` without `TH0`):** Temporarily commented `[extruder]`, `[tmc2209 extruder]`, `[heater_fan hotend_fan]` in `ebb-sb2209.cfg` + `#*# [extruder]` in `printer.cfg` and enabled `[force_move]` on the Pi via Moonraker so Klipper reached `READY` (`mcu` & `EBBCan` active, `rx_error=0`, `tx_error=0`, `EBBCan` `bytes_retransmit=0`, `throttled: {'bits': 0, 'flags': []}`, `QUERY_PROBE` `0` / open).
  * **TMC2209 UART & Telemetry (`DUMP_TMC` pre- and post-motion on `stepper_z`..`stepper_z3`):** All 4 drivers verified over UART (`version=0x21`, `cs_actual=21` = `~1.215 A` RMS / `~1.72 A` peak from `run_current: 1.2`, SpreadCycle `stealthchop_threshold: 0`, post-motion `GSTAT: 0x00000000`, `DRV_STATUS: 0x80150000` — zero reset/otpw/ot/short/open-load flags). Post-run board sensors stayed cool: `Octopus: 26.8 °C`, `EBB_NTC: 33.2 °C`, `Pi: 41.9 °C`, `heater_bed: 22.8 °C` *(Z motors have no onboard temp sensor; slight chirp on start/stop/crawl is normal TMC2209 SpreadCycle behavior)*.
  * **`FORCE_MOVE` (`VELOCITY=2`, `188-2GT` loops only) Confirmed All 4 `dir_pin` Settings Correct (`+Z` = top of `80T` pulley / `188T` belt moves toward motor):**
    * **`Z0` (`stepper_z`, `MOTOR2_1`, `dir_pin: PG3`, Front Left):** Smooth & **`CW`** (viewed from Front) ✅
    * **`Z1` (`stepper_z1`, `MOTOR3`, `dir_pin: !PC1`, Rear Left):** Smooth & **`CCW`** (viewed from Back) ✅
    * **`Z2` (`stepper_z2`, `MOTOR4`, `dir_pin: PF10`, Rear Right):** Smooth & **`CW`** (viewed from Back) ✅
    * **`Z3` (`stepper_z3`, `MOTOR7`, `dir_pin: !PA14`, Front Right):** Smooth & **`CCW`** (viewed from Front) ✅
  * **Revo 60W Thermistor Bench Findings:** Measured **`94 kΩ`** unplugged at `21 °C` ambient (`~26.3 °C` on `104NT` warm from handling — electrically intact). BTT EBB SB2209 connector specs verified: **`TH0` = `PH2.0-2PIN`** (`2.0 mm` pitch, min `103 mm` / rec `120–130+ mm`; splice with **`AWG 26` `PTFE`/`FEP`** wire with `≤ 1.5 mm` insulation OD), **`HE0` = `MX3.0-2PIN`** (`3.0 mm` pitch, min `130 mm` / rec `150–160+ mm`, add slack for G2E `12 mm` standoff). Ceramic HeaterCore remains intact in its white fiberglass sleeve, but bare thermistor wire ends exit near the core → **must insulate each lead individually** with **Kapton tape or PTFE/fiberglass sleeve** near the hot zone (`> 125 °C`; standard heatshrink only in cooler upper channel).
  * **Chamber LED (`HE2` / `PB10`) & Webcam Verification (`2026-12-10`):**
    * **`24V` Chamber LED (`HE2`, Full `5 m` Reel Bench Test):** Connected full **`5 m` reel (`24V 6500K 5 W/m 4 mm IP20 Ra 90`, `25 W` / `~1.04 A`)** to Octopus **`HE2`** (`+` Left = Red `+24V`, `-` Right = Black `PB10`, `F3 15 A` rail) with temporary `[output_pin caselight]` (`pin: PB10`, `pwm: true`, `cycle_time: 0.01`); verified clean PWM dimming (`15% → 50% → 100% → 0%`) and measured **`24 V DC`** across `HE2 +` / `HE2 -` at `100 %` with `throttled: {'bits': 0, 'flags': []}`. *(Note: during bench current probing, `T58C` multimeter was briefly touched across `HE2` in `mA` mode causing a small spark — `HE2` MOSFET & `F3` verified 100% unharmed via `15% → 100% → 0%` + `24 V` check; re-check/replace `T58C` internal `mA` fuse before future `mA` measurements.)*
    * **`icSpring` Webcam & Crowsnest:** Re-verified live (`/webcam/?action=snapshot` `HTTP 200 OK`, `30780` bytes JPEG; currently on default `crowsnest.conf` `640×480 @ 15 fps`, `/dev/video0`). Safe to unplug at RPi 4 blue USB 3.0 port during remaining mechanical build/gantry work.
  * **Pi Config Restored:** Turned `caselight` off (`VALUE=0`), restored byte-identical repo `printer.cfg` and `ebb-sb2209.cfg` onto `192.168.1.120` (`diff = 0`), and restarted firmware (`shutdown` on `TH0` until Revo thermistor is wired and plugged in).
* [x] **Revo 60W Thermistor (`TH0` / `EBBCan:gpio27`) Live Verification (`2026-12-13`):**
  * **Spliced & Crimped:** Wired Revo 60W thermistor onto **`AWG 24` PTFE** cable and crimped **`PH2.0-2PIN`** using **Engineer PA-09** (`1.4 mm` conductor / `1.6 mm` insulation dies); connected cleanly to **`TH0`** on EBB SB2209 RP2040.
  * **Live Klipper Check (`192.168.1.120`):** Booted straight into **`READY`** (`Printer is ready`) with unmodified repo config (`EBBCan` `bus_state=active`, `rx_error=0`, `tx_error=0`, `bytes_retransmit=0`, `throttled: {'bits': 0, 'flags': []}`).
  * **Sensors & Reactivity:**
    * Initial steady reading: `extruder` `26.00–26.08 °C` (`heater_bed` `23.23–23.26 °C`, `EBB_NTC` `27.43–27.69 °C`, `Octopus` `21.88 °C`, `Pi` `31.64 °C`).
    * **Wiggle Test (6 s @ 1 Hz):** Rock-solid **`25.51–25.55 °C`** (`±0.02 °C`, zero dropouts/shutdowns).
    * **Finger Warmth Test (6 s @ 1 Hz):** Smooth NTC rise **`26.84 → 27.03 → 27.17 → 27.32 → 27.45 → 27.61 °C`** while `heater_bed` held steady at `23.26–23.29 °C`.
  * **Pause Note:** Paused build temporarily to order screws; `HE0` (`MX3.0-2PIN`), `ChaoticLab Tap V2`, `T3`, and `FAN4` remain pending.
* [ ] **Toolhead & Chamber Prep Handoff Specs *(For Next Build Session / Next Agent)*:**
  * **1. Revo 60W HeaterCore Prep (`TH0` & `HE0` on EBB SB2209 RP2040 + G2E `12 mm` Standoff):**
    * **Current State:** Ceramic HeaterCore remains intact inside the white fiberglass sleeve and measures **`94 kΩ`** unplugged at `21 °C` ambient (`~26.3 °C` on `104NT` warm from handling — electrically intact), **but the two thin thermistor lead wires are bare directly outside the white fiberglass sleeve exit**.
    * **Hot-Zone Insulation (CRITICAL):** Never put both bare thermistor leads in one sleeve, and **do NOT use ordinary polyolefin heatshrink (`~125 °C` max) near the HeaterCore / below the heatsink** (`265–300 °C` operating zone). Wrap **each bare wire individually** with **Kapton tape** or slide thin **PTFE / fiberglass sleeving** over each wire separately near the white sleeve exit; standard heatshrink is safe only higher up above the red heatsink in the StealthBurner channel.
    * **Mechanical / Wiggle Check:** Measure resistance across both leads (`200 kΩ` range) while gently flexing them — must stay steady (`~95–125 kΩ`) with zero jumps to `OL` or `0 Ω`. If the HeaterCore was pulled/rotated out of the red heatsink, verify retaining spring & silicone sock seating and per E3D docs rotate **anti-clockwise only** to orient leads.
    * **Splicing & EBB Connectors (G2E + `12 mm` Standoff):**
      * **`TH0` (`EBBCan:gpio27`, non-polarized):** Target **`PH2.0-2PIN`** (`2.0 mm` pitch `2Way` housing + terminals in EBB bag). BTT CW2 manual minimum is `103 mm` (rec `120–130 mm`); allow **`~135–150 mm`** (measure live on G2E + `12 mm` standoff + 2–3 cm service slack). Splice/extend with **`AWG 26` `PTFE`/`FEP`** wire (**critical JST-PH limit: insulation O.D. `≤ 1.5 mm`**, strip `1.2–1.7 mm`), stagger the two solder joints `1–1.5 cm` apart in a straight channel section, heatshrink each joint individually, and re-verify `~95–125 kΩ` across the finished `PH2.0-2PIN` pins before connecting (power OFF).
      * **`HE0` (`EBBCan:gpio7`, non-polarized):** Target **`MX3.0-2PIN`** (`3.0 mm` pitch `2Way` housing + terminals in EBB bag; or keep Revo Micro-Fit pigtail + shorten extension cable). BTT CW2 manual minimum is `130 mm` (rec `150–160 mm`); allow **`~165–180 mm`** for `G2E + 12 mm` standoff (use `20–22 AWG` silicone/PTFE if custom-terminating `60W` 24V heater leads).
  * **2. ChaoticLab CNC Voron Tap V2 Prep & EBB SB2209 RP2040 Wiring Warning:**
    * **Mechanical Prep:** Check the ChaoticLab CNC Tap V2 linear rail carriage for smooth, zero-play vertical travel with crisp magnetic return (clean/lubricate lightly if gritty, confirm magnets flush and mounting screws secure, check StealthBurner + G2E wire clearance so the ~2 mm Tap travel never pinches wires).
    * **⚠️ CRITICAL Wire-Color & Pinout Warning:** ChaoticLab Tap V2 supports **`5V–24V`**, **but factory harness wire colors are often non-standard** (e.g., `Red = V`, `Blue = G (GND)`, `Black = S (Signal)`). **Always read the `V` / `G` / `S` silkscreen directly on the Tap V2 sensor PCB — NEVER trust wire colors!**
    * **⚠️ CRITICAL `ebb-sb2209.cfg` Mismatch to Fix:** `klipper_config/ebb-sb2209.cfg` currently sets `pin: ^EBBCan:gpio6` with a stale comment claiming a `5V` jumper (`Ensure Probe voltage jumper is set to 5V!`). On **EBB SB2209 RP2040 V1.0.1**, `GPIO6` is actually the 3-pin **`IND Or FAN`** port (`VIN` = `24V`, `GND`, `GPIO6` with `IND`/`FAN` + `NPN` jumpers — NO `5V` jumper). Per the official **BTT EBB SB2209 RP2040 Manual (p. 17 `USE WITH VORON TAP`)**, the recommended Tap header is the 5-pin **`Probe`** port (`PH2.0-5PIN` housing in EBB bag, `~100–125 mm` wire length incl. G2E slack):
      * **Pin 2 (`+5V`)** → Tap PCB **`V`**
      * **Pin 3 (`GPIO22`)** → Tap PCB **`S`**
      * **Pin 4 (`GND`)** → Tap PCB **`G`** *(Pin 1 is also `GND`; Pin 5 is `GPIO21`)*
      * *(Alternative: 3-pin `Endstop` `PH2.0-3PIN` `+5V / GND / GPIO24` → `^EBBCan:gpio24`; only keep `gpio6` `IND Or FAN` if deliberately powering Tap V2 with `24V` `VIN` + `IND` jumper installed.)*
    * **Pre-Homing Software Check:** Update `[probe]` `pin:` in `klipper_config/ebb-sb2209.cfg` to match the physical port (`^EBBCan:gpio22` or `^!EBBCan:gpio22` if inverted), verify onboard Tap LED switches cleanly (`Blue ↔ Red`) on manual lift, and confirm **`QUERY_PROBE`** toggles **`open` ↔ `TRIGGERED`** before ever homing Z (`activate_gcode` keeps nozzle `≤ 150 °C` when probing).
  * **3. `24V` Chamber LED Wire Length Budget (`350 mm` Frame: `510 × 510 × 530 mm`, `470 mm` Inner Bars):**
    * **LED Strip Pieces (`24V 6500K 5 W/m 4 mm IP20`):** Max **`~40–44 cm`** straight per top `470 mm` bar (keep clear of top Z-idlers/corner brackets; **never fold flat 90° around corners** — cut at printed `+`/`-` pads and bridge corners with short wire).
      * **2-Strip Layout (Left + Right Top):** `2 × ~42–44 cm` ≈ **`0.85–0.90 m`** total (`~4.5 W` / `~0.19 A`), plus **`~50–55 cm`** `2× AWG 22` top crossover wire (`+`→`+`, `-`→`-`) tucked in the rear/front top 2020 slot.
      * **3-Strip "U" Layout (Left + Rear/Front + Right Top):** `3 × ~42–44 cm` ≈ **`1.25–1.32 m`** total (`~6.5 W` / `~0.27 A`), plus `2× ~8–12 cm` corner jumper bridges.
    * **Main Feed Cable (Top Frame Corner → Octopus `HE2` / `PB10`):** **`~1.10–1.30 m` (cut `~130 cm` of `2× AWG 22` red/black silicone or PTFE)**: runs `~55–60 cm` down the `530 mm` rear `Z1`/`Z2` column via `z_belt_cover` cable slot + deck pass-through, `~35–55 cm` through bay ducts to Octopus bottom-left `HE2`, plus `~15 cm` trim/service slack (crimp ferrules for `0.4 N·m`: **`+` Left / `-` Right**). *(If routing two separate drops down `Z1` and `Z2`: `2 × ~1.15–1.25 m` joined in a bay WAGO + `~15 cm` pigtail to `HE2`.)*
    * **Short-Circuit Protection (`4 mm` `IP20`):** Tin wire ends only `2–3 mm`, cover every solder joint and exposed cut strip end with heatshrink/Kapton, AND line the 2020 aluminum extrusion slot floor with **Kapton tape** before adhering strips.
* [x] **Electronics & CAN Bench Test:** 100% verified (Pi 4, U2C v2.1, EBB SB2209 RP2040 flashed with Katapult + Klipper, UUID discovered, 60 $\Omega$ bus termination verified).
* [x] **24V PSU (`RSP-200-24`), DIN Mounts & WAGO Power Bus (2026-11-19, Wired 2026-12-04):**
  * Printed and installed **DIN Rail End Stops** on the 35 mm DIN rail; **MeanWell RSP-200-24**, **Raspberry Pi 4**, **BTT U2C v2.1**, and **Octopus** mounts/rails in place.
  * Wired the **central 24V `WAGO 221-415` (`32 A` IEC, `0.14–4 mm²`) distribution bus (2026-12-04):**
    * Main feeders from `RSP-200-24` `+V` / `-V` with Red fork lugs torqued to **`0.9 N·m`** (within `0.8–1.0 N·m` / `8–10 kgf·cm` spec), bare `~11 mm` in WAGO.
    * Octopus `POWER +/-`, `MOTOR POWER +/-`, and `BED POWER +/-` branches fastened at **`0.4 N·m`** (within `0.4–0.5 N·m` M2.5 rising-cage spec); Port 5 reserved for `CANBUS +24V/GND`. Mains unplugged; `USB-PWR` (`J68`) on Octopus physically removed on `2026-12-09` (`USB_5V` on EBB verified absent).
  * **Hardware & Lubricants Verified Ready (2026-12-04):**
    * Full new set of LDO steppers on hand: `4× LDO-42STHZ48-2004AC` (`1.8°`, Z0–Z3), `2× LDO-42STH48-2004MAH(VRN)` (`0.9°`, A/B), `1× LDO-36STH20-1004AHG(9T)` (G2E).
    * Linear rail grease: **Motorex Fett 190 EP** (lithium soap, NLGI 2 `KP2K-30`, `190 mm²/s` @ 40 °C, `−30` to `+120 °C`) on Z rails; **Super Lube `21030`** (synthetic PAO + PTFE, NLGI 2) available for X (`MGN12H`) — clean factory shipping oil off completely first and **never mix greases within the same rail**.
    * **Chamber LED Strip on hand:** `24V`, `6500K`, `5 W/m`, `4 mm` wide, `IP20`, `Ra 90` (`5 m` reel; plan `~1.0–1.5 m` = `~5–7.5 W` / `~0.2–0.3 A` on `HE2` / `PB10`).
    * **Filament Sensor on hand:** BTT Smart Filament Sensor (`SFS V2.0 / V2.1`, check exact Y-cable pinout for `DIAG4`/`PG12` + `DIAG5`/`PG13`).
* [x] **USB Webcam Bench Test (`icSpring`, 2026-11-19) & Sustained Datarate / RPi 4 Spec Verification (2026-11-20):**
  * Detected plug-and-play via Linux `uvcvideo` (`lsusb`: `32e6:9221 icSpring icspring camera`, serial `24091116320721`, `bcdUSB 2.00` High-Speed `480 Mbit/s`, isochronous video endpoint up to `3×1024 B`, `bMaxPower: 100mA` descriptor / ~0.5–1.3 W active).
  * `v4l2-ctl` capabilities: native **`MJPG`** at `1920×1080`, `1280×720`, and `640×480` (`15 / 30 fps`); `YUYV` at `640×480` (`30 fps`). Fixed focus (no autofocus hunting), `power_line_frequency=50Hz`, `white_balance_automatic=0` (`5600 K` default).
  * **2026-11-19 check:** Verified `1280×720` MJPG snapshot and **5 s `1920×1080 @ 30 fps` recording (`149` frames in `5.04 s`, `~28.2 Mbit/s`) + live `mpv` feed** — sharp wide-angle lens, zero drops.
  * **2026-11-20 live `v4l2-ctl --stream-mmap` & sustained stream test:**
    * `1920×1080 MJPG` (30 fps requested): **~19.8–25.8 fps**, **~141–145 KB/frame** (`~22.5 Mbit/s` / `~2.8 MB/s` at 19.86 fps), **0 dropped frames** (consecutive sequence numbers; `auto_exposure=3` Aperture Priority Mode lengthens exposure to ~50 ms in dim lighting). `640×480 YUYV` streamed cleanly at `~19.85–19.88 fps`.
    * Sustained **~5m46s `mpv` Wayland (`gpu-next`) `1920×1080` MJPG stream**: **0** kernel USB / `xhci_hcd` / `uvcvideo` errors, resets, or disconnects (`journalctl -k`).
  * **2026-12-04 USB-A Extension Cable + Webcam Stress Test (on host PC, `uvcvideo`):**
    * Negotiated **USB 2.0 High-Speed (`480M`)** cleanly through the new **USB-A extension cable** (`lsusb -t`).
    * `1920×1080 MJPG` (`20.46 s`, 30 fps requested): `seq 1..299`, **0 dropped frames**, **14.61 fps** avg (`63.64 / 67.02 / 68.40 ms` delta), `118.0–119.8 KB/frame`, **14.25 Mbit/s** sustained (`36.44 MB` total).
    * `640×480 YUYV` uncompressed signal stress test (`5.25 s`): `seq 1..102`, **0 dropped frames**, **19.44 fps**, exact `614400 B` per frame, **95.56 Mbit/s** sustained (~6.7× 1080p MJPG bandwidth).
    * **0** kernel USB, `xhci_hcd`, or `uvcvideo` errors/resets (`journalctl -k`). Ready for Voron RPi 4 installation (final live EMI/Crowsnest check in Next Step 5).
  * **RPi 4 USB 3.0 & Multi-Device Budget Verified:**
    * **Blue USB-A (USB 3.0) port:** Backwards-compatible; `bcdUSB 2.00` camera negotiates **USB 2.0 High-Speed (480 Mbit/s)** on the blue port.
    * **Combined Bandwidth (Webcam + Octopus v1.1 + U2C v2.1):** `~35–40 Mbit/s` total (`~22–34 Mbit/s` 1080p MJPG webcam + `<1 Mbit/s` each for USB 2.0 Full-Speed Octopus & U2C) — well within RPi 4's `480 Mbit/s` USB 2.0 bus / `4 Gbit/s` PCIe xHCI link.
    * **Combined USB 5V Power:** `~150–200 mA` total (`100 mA` webcam + `~50–100 mA` U2C + `~0 mA` Octopus with `USB-PWR`/`VBUS` 5V jumper removed) out of RPi 4's `1200 mA` shared USB limit (requires solid `5.1V 3A` RPi 4 PSU).
* [x] **Thermistor Cable Repair & Bay Disassembly (2026-11-16):**
  * Thermistor cable repaired (live Klipper check pending power-on).
  * Bottom electronics bay cables unplugged to reseat **Octopus v1.1**, **Raspberry Pi 4**, and **BTT U2C v2.1** on DIN rails.
  * Printed `Octopus_bracket_set.stl` (verified from STL: `96.6 mm` bar, `90.5 mm` ear spacing, `7.0 mm` ear offset, `4 mm` bar + `3 mm` standoff = `7 mm`; mount **ears pointing INWARD** toward board center so DIN clips sit **OUTER** at `~164 mm` span for maximum stability; check lower bar clearance vs USB-C plug; align `pcb_din_clip` release tabs consistently toward the accessible side).
  * Identified and removed/retired unnecessary previous-owner wiring: unused 4-color SFS-style `STOP`/`DIAG` cable and obsolete `ABL` inductive-probe lead (`^PG15`, replaced by Voron Tap V2 on `EBBCan:gpio6`).
  * Verified USB-A to USB-C data+power cable with BTT U2C (`lsusb`: `1d50:606f`, `can0` detected).
  * Inspected 24V PSU & Octopus power harness:
    * PSU is **MeanWell RSP-200-24** (`200 W` / `~8.3 A` total across 3× `+V` and 3× `-V` M3.5 terminals; terminal torque **0.8–1.0 N·m**; bottom M4 holes `150×50 mm`, max **3 mm** screw depth).
    * LDO harness uses 3× `+` (`POWER +`, `MOTOR POWER +`, `BED POWER +`) and 1× `-` (`POWER -`), since Octopus `-` (`GND`) terminals share an internal ground plane; 2× `-V` PSU terminals are free (one can take CAN umbilical `GND` directly).
    * **If replacing the stiff LDO harness with `18 AWG` silicone (~7–10 A continuous in bay ducts):** MUST run **separate `-` (`GND`) wires** for both `POWER` and `MOTOR POWER` (do NOT share a single `18 AWG` return wire for motors + logic!), with ferrules on Octopus terminals and fork lugs on the PSU. `18 AWG` is also plenty for CAN umbilical `24V`/`GND` (`~2.5–3.5 A`).

### USB Cable Measurements & Ordering Specs (2026-11-16)
* **Measured Lengths (Net + Recommended Order Length incl. Slack):**
  1. **RPi 4 (USB 2.0) $\leftrightarrow$ BTT U2C v2.1 (USB-C):** `30 cm` (duct) + `5 cm` (RPi) + `8 cm` (U2C) = **`43 cm` net $\rightarrow$ order `50 cm` (0.5 m)** *(Cable 1 bench-verified 2026-12-04 via BTT U2C: `1d50:606f` `budgetcan gs_usb` @ `12M`, `can0` up, 0 disconnects/errors on wiggle test)*
  2. **RPi 4 (USB 2.0) $\leftrightarrow$ BTT Octopus v1.1 (USB-C):** `25–30 cm` (duct) + RPi/Octopus leads $\approx$ **`35–40 cm` net $\rightarrow$ order `50 cm` (0.5 m)** *(Cable 2 bench-verified 2026-12-04 via BTT U2C: `1d50:606f` `budgetcan gs_usb` @ `12M`, `can0` up, 0 disconnects/errors; live Octopus serial enumeration pending 24V power-on with `USB-PWR` removed)*
  3. **5V PSU (RS-25-5) $\rightarrow$ RPi 4 (USB-C Power):** `5 + 7 + 14 + 14 + 2` = **`42 cm` net $\rightarrow$ order `50 cm` (0.5 m)** *(needs thick `18–20 AWG` power wires / 3A-rated USB-C cable or 2-wire 90° USB-C pigtail to prevent RPi undervoltage; strip/crimp PSU end with ferrules or fork lugs for RS-25-5 screw terminals)*
* **Ordering Guidelines:**
  * **Jacket:** **NOT braided** (no nylon sleeve – too stiff, snags on duct teeth); use soft **silicone, TPE, smooth PVC, or FPC ribbon** USB cables.
  * **Data Specs (for U2C & Octopus):** Must be **shielded USB 2.0 data-sync cables** (no charge-only cables; USB 3.0 is unnecessary and stiffer). Avoid stacked plug-in 90° adapters (prefer molded 90° cables).
  * **Right-Angle (90°) Connector Checks Before Ordering:**
    * **USB-C end:** Check whether the 90° exit needs to go **sideways (left/right parallel to PCB)** vs **up/down** (note: USB-C flips 180° for up/down, NOT for sideways-vs-up!). On RPi 4 power, watch clearance next to Micro-HDMI 0.
    * **USB-A end (RPi 4):** USB-A is **not reversible** and the two black USB 2.0 ports are stacked vertically right beside the blue USB 3.0 ports! Ensure two stacked 90° USB-A plugs exit in a non-blocking direction (e.g., both sideways away from the USB 3.0 ports, or straight USB-A at Pi + 90° USB-C at Octopus/U2C if Pi has clearance).
  * **USB Webcam Extension Cable (`icSpring` 1080p Camera $\rightarrow$ RPi 4 blue USB 3.0 port):**
    * **Acquired & stress-tested (2026-12-04):** Passes `480M` High-Speed MJPG (`14.25 Mbit/s`) and uncompressed YUYV (`95.56 Mbit/s`) with **0** dropped frames or kernel errors.
    * **Do NOT splice/solder** the tiny `28–30 AWG` twisted `D+`/`D-` pair or break the 5th shield wire (480 Mbit/s impedance & shielding are critical near stepper/230V wiring). Secure the USB-A coupling with heatshrink/electrical tape, mount the camera low/front (cooler during ABS prints), route via lower 2020 slot $\rightarrow$ left data duct / rear deck cutout (avoid 230V duct), and route chamber LED wires (`HE2`/`PB10`) via rear `Z1`/`Z2` & `z_belt_cover` wire pass-through.

### CAN Umbilical Support & Shopping Notes (2026-11-16, Updated 2026-11-21)
* **Measured CAN Cable Outer Diameter (2026-11-21):** **`5.65 mm`** *(fits comfortably inside the `3–6.5 mm` PG7 gland seal on its own with ~`0.85 mm` clearance remaining; an `0.8 mm` piano-wire spine sits right at ~`6.45 mm` combined if run through the gland, whereas `2.4–3.0 mm` trimmer line or an outer PET sleeve must terminate/heatshrink cleanly at the PG7 gland).*
* **Purpose:** Keeps the floating CAN umbilical (`1_G2E_CAN_Cable_Mount_PG7.stl` at toolhead to rear frame) arched cleanly upward so it never sags into A/B belts or extrusions.
* **What to buy (choose ONE spine + sleeve):**
  1. **Internal Spine (pick one):**
     * **Option A (Preferred): Spring Steel / Piano Wire `0.8 mm`** (gold standard for 350 mm Voron; up to `1.0 mm` only for extra-heavy bundles; `≥1.2 mm` is too stiff). ⚠️ **Must round/file cut ends and seal with heatshrink/glue** so it cannot puncture wire insulation; clamp ends mechanically only.
     * **Option B (Safer/simpler): Nylon Trimmer Line (weed-whacker cord) `2.4–3.0 mm`** (safer around wires, easy to cut, though nylon can take a slight permanent bend in hot chambers over time).
  2. **Outer Sleeve:** **PET Expandable Braided Sleeve `8–10 mm`** (melt cut ends slightly with a lighter; route CAN cable + spine together inside the sleeve, and terminate/heatshrink the sleeve cleanly at the PG7 gland if all layers together are too tight inside the `3–6.5 mm` PG7 seal). *(Note: Do NOT use braided USB cables in the bottom bay ducts; braided PET sleeve is specifically for the upper moving CAN umbilical.)*

### Electronics Bay Bottom Panel Notes (2026-11-21, Updated 2026-12-04)
* **Current Status:** Multi-piece **`469 × 469 × 3 mm` bottom cover printed in ASA** (with overlapping lap edges and `X` alignment marks); pending assembly & 24 h flat curing.
* **Assembly Plan:** Dry-fit `X` marks (`469 × 469 mm` square), brush **100% pure acetone** (or ultra-thin ASA slurry) evenly on lap faces—avoid thick slurry inside the lap so joints close flush—then add a thin ASA-slurry fillet on the inside step. Clamp flat for **24 h** using Bessey 360 (`110 mm` throat / `300 mm` span) clamps with flat bridging slats over `Backpapier`.
* **Mounting & Weight:** Attaches only at the outer perimeter extrusions (no center cross-bars underneath) via `bottom_panel_hinge_x2` (rear) + `bottom_panel_clip_x4` (front/sides), or via VHB magnetic clips (`~780–850 g` for `3 mm` PMMA/ACM → use `6–8+` N52 `6×3 mm` or larger magnets + IPA-prepped VHB, optionally keeping rear printed hinges).
* **Alternative Sourcing Options (CH, if ever replacing with single-sheet acrylic/ACM):**
  * **Preferred (non-conductive, zero-cutting):** `3 mm` **Plexiglas® / Acrylglas (PMMA)** cut to `469 × 469 × 3 mm` (e.g. `faserplast.ch` `330000.008` ~CHF 76.60/m² excl. VAT + CHF 15 `Kleinmengenzuschlag` under CHF 50, or BAUHAUS / HORNBACH `Acrylglas` / `Acrylcolor`).
  * **Alternative rigid option:** `3 mm` **Alu-Verbundplatte / Alu-Dibond** (ACM, ~840 g; note outer `0.3 mm` aluminum skins + raw edges are conductive—deburr edges, keep `RSP-200-24` 230V terminal cover installed, and ensure 2020 frame PE earth).
  * **Budget DIY fallback:** `500 × 500 mm` **Neogard `Kunstglas` (Polystyrol)** (`2.5–4 mm`, score-and-snap `31 mm` off two edges; max `+60 °C` so strictly bottom-only, never deck) or `3–4 mm` Coroplast (`Hohlkammerplatte`, sags slightly over time). Avoid `1 mm` picture-frame glazing and flammable wood/MDF.

### Next Steps
* [x] **Next Step 1 – Print & Install 35 mm DIN Rail End Stops:**
  * Completed 2026-11-19: **MeanWell RSP-200-24** secured on the 35 mm DIN rail.
* [x] **Next Step 1b – 24V WAGO Bus & USB Data/Webcam Bench Verification:**
  * Completed 2026-12-04: 24V `RSP-200-24` → `WAGO 221-415` → Octopus power wiring torqued (`0.9 N·m` PSU / `0.4 N·m` Octopus); webcam USB-A extension (`480M`, `95.56 Mbit/s` YUYV / `14.25 Mbit/s` MJPG) and both `50 cm` `USB-A → USB-C` cables verified (`1d50:606f` `gs_usb` / `can0`).
* [ ] **Next Step 2 – Print `RSP-200-24` Terminal Cover & Compact 2× `WAGO 221-415` Mount:**
  * Print terminal cover for `RSP-200-24` and a compact 2× `WAGO 221-415` holder (single-rail `~1.5–2 cm`, 2020 extrusion M3 mount, or deck-plate mount).
* [x] **Next Step 3 – Z-Drives, Z Linear Rails & Carriages Secured:**
  * [x] **Z-Drives (`Z0–Z3`):** All 4 rebuilt, mounted, multimeter-verified, and plugged into Octopus (`MOTOR2_1`, `MOTOR3`, `MOTOR4`, `MOTOR7`).
  * [x] **Z Linear Rails (`4× MGN9H`):** Z carriages secured/taped.
  * *(Moved below to pending hardware tasks: ASA bottom panel acetone weld, `XY STOP` splice if eliminating LDO PCB.)*
* [ ] **Next Step 4 – Remaining Open Bay Wiring *(Ducts Still Open Until Tested)*:**
  * [x] Connected `Z0–Z3`, `BED_OUT` (`PA1`) → SSR, `TB` (`PF3`), `FAN2` (`PD12`, **`J60` currently @ `24V`** — verify physical fan sticker when upright before powering!), `U2C`/`Octopus`/`icSpring` USB, `RS-25-5` `5V` → RPi, and `EBBCan` (`XT30(2+2)` + `can0`).
  * [x] **Revo 60W Hotend Thermistor (`TH0` / `EBBCan:gpio27`) (`2026-12-13`):** Crimped **`PH2.0-2PIN`** onto `AWG 24 PTFE` (`PA-09` `1.4 / 1.6 mm`), verified `READY`, wiggle test (`25.51–25.55 °C`), and finger warmth test (`26.84 → 27.61 °C`).
  * [ ] **Revo 60W Heater (`HE0` / `EBBCan:gpio7`, `MX3.0-2PIN`):** Crimp **`MX3.0-2PIN`** (`~165–180 mm` for G2E + `12 mm` standoff), verify mounting & hotend fan before heating (plus stick blue TMC2209 heatsink on EBB back `1–2 mm` clear of `E0` pins if not yet attached).
  * [ ] **Chamber Thermistor (`T3` / `PF7`):** Plug into `J49` (`T3`, rightmost 2-pin thermistor header) when routed/ready.
  * [ ] **Noctua Bay Fans (`FAN4` / `PD14`):** Check fan voltage sticker (`12V` → set `J62` to **Middle/Yellow `12V`**) before plugging in.
  * [ ] **`XY STOP` (`DIAG3`/`PG11` & `DIAG0`/`PG6`):** Connect/splice when assembling gantry (`~0 Ω` untouched, `OL` pressed; `GND` middle, signal outer, `5V` empty).
  * [x] **24V Chamber LED (`HE2` / `PB10`) Bench Test (`2026-12-10`):** Verified full `5 m` reel (`25 W` / `1.04 A`, `24 V DC` measured on `HE2`) on `HE2` (`+` Left / `-` Right) with `[output_pin caselight]` PWM dimming (`15%–100%`). Final frame mounting (`2× ~42–44 cm` or `3× ~42–44 cm`, `~1.30 m` main `AWG 22` feed + `~0.50–0.55 m` top bridge, Kapton/heatshrink over joints & 2020 slot floor, ferrules on `HE2`, uncomment `[output_pin caselight]` in `printer.cfg`) goes in top inward/downward 2020 slots **after** gantry, top Z-idlers, and panel clips are placed.
  * [ ] **ChaoticLab CNC Tap V2 (`Probe` / `EBBCan:gpio22` `PH2.0-5PIN`):** Verify `V` / `G` / `S` silkscreen directly on Tap PCB (do not trust wire colors), wire Pins 2–4 (`+5V / GPIO22 / GND`), and update `[probe]` `pin:` in `klipper_config/ebb-sb2209.cfg` (`gpio6` comment is stale; check `QUERY_PROBE` + LED flip before homing).
  * [ ] **BTT SFS (`V2.0 / V2.1`, optional now or with Bowden):** Verify exact sensor & Y-cable pinout (`5V`/`GND`/`Signal`) against Octopus silkscreen before connecting Switch → `DIAG4` (`PG12`) and Motion → `DIAG5` (`PG13`), and add `[filament_switch_sensor]` + `[filament_motion_sensor]` to `printer.cfg`.
  * **Actual Bay Routing Note:** Right-side steppers (`Z2`→`MOTOR4`, `Z3`→`MOTOR7`) route down the right channel → bottom cross channel → center → Octopus; `24V` main PSU→Octopus leads run cleanly above the center duct (verify below 2020 bottom-panel plane); `BED_OUT` crosses center duct at ~90°; keep 230V AC double-insulated and avoid bundling steppers tightly parallel with USB/CAN.
* [ ] **Next Step 5 – Remaining Open Bench Verification *(Before Gantry / Closing Ducts)*:**
  * [x] Verified Pi boot (`192.168.1.120`, `throttled: 0`), `Octopus` MCU (`118 commands`), `EBBCan` on `can0` (`0 rx/tx errors`), `TB` (`22.7–22.8 °C`), and `icSpring` webcam (`HTTP 200`).
  * [x] **Z-Drives `Z0–Z3` (`188-2GT` bench check, 2026-12-10):** Verified `DUMP_TMC` UART & `FORCE_MOVE` rotation directions (`Z0=CW`, `Z1=CCW`, `Z2=CW`, `Z3=CCW`) + `QUERY_PROBE` (`open` at rest).
  * [ ] Once printer is upright: remove under-bed fan cover to verify exact voltage rating (`24V` vs `12V`/`5V`) before powering **`FAN2` (`chamber_heater`)** with current `J60 = 24V` jumper (drop `J60` to `5V`/`12V` first if fans are lower voltage!).
  * [x] **`24V` Chamber LED (`HE2` / `PB10`) & `icSpring` Webcam Crowsnest check (`2026-12-10`):** Full `5 m` LED reel verified on `HE2` (`15%–100%` PWM); webcam verified on `640×480` (`HTTP 200`, safe to unplug for build).
  * [x] **Klipper `READY` & Live Temps with `TH0` (`2026-12-13`):** Verified Mainsail/Moonraker `READY` on unmodified config with Revo thermistor on `TH0` (wiggle + finger test passed; `heater_bed: 23.3 °C`, `EBB_NTC: 27.7 °C`, `Octopus: 21.9 °C`, `Pi: 31.6 °C`).
  * [ ] Verify **`QUERY_ENDSTOPS`**, physical **`QUERY_PROBE` press test (`Tap V2` → `TRIGGERED`)**, and **`STEPPER_BUZZ` on `A/B`** once plugged/mounted.
  * [ ] Set `txqueuelen 1024` in `/etc/network/interfaces.d/can0` on Pi (currently `128`) and update `klipper_config/crowsnest.conf` (`1280×720` or `1920×1080` @ `15–20 fps`, `/dev/v4l/by-id/...`, `white_balance_automatic=1` once mounted).
  * [ ] **ASA Bottom Panel:** Acetone-weld overlapping lap joints (`X` marks, `469 × 469 mm`) and leave clamped flat for 24 h.
* [ ] **Next Step 6 – Y/X Rails, XY Gantry & Belts, Stealthburner & Final Verification:**
  * Finish prepping **`2× Y (MGN9H` smoothest pair)** + **`1× X (MGN12H`, Super Lube `21030`)** rails; assemble gantry with CNC XY-joints, CNC Tap V2, and **`0.9°` `LDO-42STH48-2004MAH(VRN)`** A/B motors (`full_steps_per_rotation: 400`); install Stealthburner heat-set inserts.
  * Route `8 mm` CAN umbilical wrap from bay/DuPont end and terminate sleeve + spine cleanly at the PG7 gland (`5.65 mm` cable passes through PG7 alone); verify full travel before trimming CAN slack, close ducts after open tests pass, and re-verify `QUERY_ENDSTOPS`, `QUERY_PROBE`, and thermistors.
* [ ] **Next Step 7:** Mount cured `469 × 469 × 3 mm` ASA bottom panel and print remaining electronics bay mounts (`rs25_psu_bracket.stl`, `bed_wago_mount.stl`, etc.), 350 mm skirts (check foot clearance & `12V` jumper when reinstalling the taller rubber-mounted Noctua mainboard fan shroud), and panel/door hardware (`bottom_panel_hinge_x2`, `bottom_panel_clip_x4`, etc.).
