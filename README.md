# KFC (kerbal space flight computer)
## Overview

KFC flies a Kerbal Space Program (KSP) rocket to orbit using an ESP32-S3 board as the flight computer. A Python bridge on the PC sends telemetry to the board over Wi-Fi. The board decides throttle and pitch, and the bridge applies them in the game.

The target is an apoapsis of 100 km and a periapsis of at least 80 km, launching east (heading 90°). The firmware calls the board ShrikeFi. Vicharak's [Shrike-fi](https://docs.zephyrproject.org/latest/boards/vicharak/shrike_fi/doc/index.html) pairs an ESP32-S3 with a small FPGA; this code does not use the FPGA.

The repository also holds a PC-only autopilot, a flight data recorder and a connection test.

## Setup and running

You need KSP with the [kRPC](https://krpc.github.io/krpc/) server mod, Python, ESP-IDF, and the board on the same Wi-Fi network as the PC. The scripts connect to kRPC with default settings, so they expect KSP on the same machine.

### Wiring

| Part | Board pin | Notes |
| --- | --- | --- |
| Start button | GPIO 17 | Wire to ground; the internal pull-up is enabled |
| OLED SDA | GPIO 16 | 128×64 SSD1306, I2C address `0x3C` |
| OLED SCL | GPIO 15 | 400 kHz |

The OLED is optional. For a 1.3" SH1106 screen, set `OLED_COL_OFFSET` to 2 in `display.c`. Some modules use address `0x3D`.

### Flash the firmware

1. Set `WIFI_SSID` and `WIFI_PASSWORD` in `main/main.c`.
2. Build and flash with ESP-IDF 6.1 

```bash
cd shrikefi_ksp/esp32_kfc
idf.py set-target esp32s3
idf.py build
idf.py -p <PORT> flash monitor
```

3. Note the address in the `Got IP:` log line.

### Install the Python client

```bash
python -m venv ksp-env
ksp-env\Scripts\activate      # Windows; use source ksp-env/bin/activate elsewhere
pip install krpc
```

### Fly with the board

1. Start KSP, put a rocket on the launch pad and start the kRPC server.
2. Check the connection with `python test_ksp.py`. Stop it with Ctrl+C.
3. Run the bridge without `--arm` to confirm telemetry reaches the board and replies come back.

```bash
python ksp_bridge.py --shrike-ip <BOARD_IP>
```

4. Restart it with `--arm` to let the board control the rocket.

```bash
python ksp_bridge.py --shrike-ip <BOARD_IP> --arm
```

5. Hold the start button for about a quarter of a second. The board samples it only when telemetry arrives, so the bridge must be running.

Allow inbound UDP port 5007 through the PC firewall.

## Architecture

The bridge and the board exchange one JSON datagram each way per telemetry cycle. The board replies to whichever address sent the telemetry.

&#91;embedded content: KFC data flow\]

### Files

| Path | Role |
| --- | --- |
| `ksp_bridge.py` | PC side of the board-controlled flight |
| `ksp_autopilot.py` | Standalone PC autopilot, no board needed |
| `flight_recorder.py` | Logs flight data to CSV |
| `flight_data.csv` | Sample log: 225 rows, all with the rocket parked |
| `test_ksp.py` | Prints altitude and speed to test the connection |
| `shrikefi_ksp/esp32_kfc/main/main.c` | Firmware: Wi-Fi, UDP, flight logic, button |
| `shrikefi_ksp/esp32_kfc/main/display.c`, `display.h` | OLED driver and screen layout |
| `.devcontainer/`, `.vscode/`, `.clangd` | Editor and container settings, partly with machine-specific Windows paths |

### Message format

Telemetry, PC to board. The firmware updates its state only when all ten fields are numbers.

| Field | Unit |
| --- | --- |
| `seq` | Counter, starts at 1 each bridge run |
| `altitude`, `apoapsis`, `periapsis` | metres above sea level |
| `vertical_speed`, `surface_speed` | m/s |
| `pitch`, `heading` | degrees |
| `throttle` | 0 to 1 |
| `time_to_apoapsis` | seconds |

Command, board to PC:

```json
{"enable":1,"throttle":1.00,"target_pitch":72.0,"heading":90.0}
```

`enable` is 0 before launch and while a sequence reset is unconfirmed. The bridge ignores such commands.

## Code reference

### Flight phases (`decide()` in `main.c`)

| Phase | Throttle | Pitch | Moves on when |
| --- | --- | --- | --- |
| `PRELAUNCH` | 0 | 90° | Button held low for at least 50 ms |
| `ASCENT` | 1.0, then 0.2 once apoapsis reaches 95 km | Linear from 90° at sea level to 0° at 45 km | Apoapsis reaches 100 km |
| `COAST` | 0 | 0° | Time to apoapsis is under 15 s |
| `CIRCULARIZE` | 1.0 | 0° | Periapsis reaches 80 km |
| `DONE` (shown as `ORBIT`) | 0 | 90° | End state |

Heading is 90° in every phase.

**Sequence reset.** A lower `seq` than the last accepted one suggests the bridge restarted. After three consecutive lower numbers the board returns to `PRELAUNCH`, so you must press the button again.

### Firmware tasks

- `app_main` sets up the button, waits for Wi-Fi, starts the display, then starts the telemetry task. The screen stays blank until Wi-Fi connects.
- `telemetry_task` receives a packet, runs `decide()`, updates the display and sends the command.
- `display_task` redraws every 200 ms: phase, altitude, apoapsis, periapsis, speed, time to apoapsis, an altitude bar (full at 100 km) and a rocket whose flame follows throttle.
- The Wi-Fi event handler reconnects after every disconnect.

### `ksp_bridge.py`

| Setting | Value | Meaning |
| --- | --- | --- |
| `--shrike-ip` | required | Board address |
| `--arm` | off | Allows commands to reach the rocket |
| `RATE_HZ` | 10 | Telemetry rate |
| `STAGE_ACTIVATION_DELAY_SECONDS` | 1.5 | Minimum gap between automatic stagings |
| `MIN_AUTOMATIC_STAGE` | 2 | Stages 1 and 0 are never fired automatically |

The bridge limits throttle to 0–1 and pitch to 0–90°. It stages when throttle is above 0, thrust is 0.1 N or less, and the timing and stage limits allow. On Ctrl+C it zeroes the controls and releases the autopilot.

### `ksp_autopilot.py`

This flies the whole ascent from the PC and launches immediately when run. Do not run it alongside an armed bridge.

1. **Ascent:** pitch follows elapsed time: 90, 85, 75, 55, 35, 15, then 5°, changing at 5, 15, 25, 40, 55 and 70 s. Throttle drops to 0.5 at 85 km apoapsis and cuts at 95 km.
2. **Coast:** points horizontally 10 s before apoapsis.
3. **Circularize:** burns from 1 s before apoapsis until periapsis reaches 80 km, or apoapsis passes 115 km.

Read from the code, the ascent loop ends only at 100 km apoapsis but throttle is zero from 95 km. Unless apoapsis drifts up on its own, the script stays in this loop.

It fires one stage at launch and none after.

### `flight_recorder.py` and `test_ksp.py`

`python flight_recorder.py` records about 10 samples a second until Ctrl+C. It overwrites `flight_data.csv` in the current folder on each run. Columns: `timestamp`, `mission_time` (game universal time), `altitude`, `surface_speed`, `vertical_speed`, `pitch`, `heading`, `throttle`, `apoapsis`, `periapsis`.

`test_ksp.py` prints altitude, speed and vertical speed every 0.1 s.
