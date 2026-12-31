# Panda Branch Plus — Custom Firmware

Open-source custom **ESPHome** and **ESP-IDF** firmware for the **BIQU / BIGTREETECH Panda Branch Plus** (ESP32-S3 smart power distribution hub).

## Quick Hardware Reference

> **Important:** `GPIO 19` is used to control **5V-OUT 3**, which conflicts with the ESP32-S3 native USB D- pin (`GPIO 19`). Use **UART0** (and BOOT/EN strapping) for serial flashing and monitoring, and **always back up your flash** before flashing custom firmware.

### 5V Type-C Channels (Active-High Enable, Active-Low Fault)
| Port | Rating | Enable GPIO | Fault GPIO |
| --- | --- | --- | --- |
| 5V-OUT 1 | 5 V / 1.5 A | `GPIO 16` | `GPIO 15` |
| 5V-OUT 2 | 5 V / 1.5 A | `GPIO 18` | `GPIO 17` |
| 5V-OUT 3 | 5 V / 1.5 A | `GPIO 19` | `GPIO 8` |
| 5V-OUT 4 | 5 V / 1.5 A | `GPIO 4` | `GPIO 5` |
| 5V-OUT 5 | 5 V / 5.0 A | `GPIO 7` | `GPIO 6` |

### 24V MX3.0 Channels (Active-High Enable, Active-Low Fault)
| Port | Rating | Enable GPIO | Fault GPIO |
| --- | --- | --- | --- |
| 24V-OUT 1 | 24 V / 2.0 A | `GPIO 13` | `GPIO 14` |
| 24V-OUT 2 | 24 V / 2.0 A | `GPIO 21` | `GPIO 41` |
| 24V-OUT 3 | 24 V / 2.0 A | `GPIO 48` | `GPIO 39` |
| 24V-OUT 4 | 24 V / 2.0 A | `GPIO 47` | `GPIO 38` |
| 24V-OUT 5 | 24 V / 2.0 A | `GPIO 42` | `GPIO 40` |

See [docs/HARDWARE.md](docs/HARDWARE.md) for full hardware, flash, PSRAM, and high-side switch details.

## Repository Layout

- `docs/HARDWARE.md` — Hardware specifications, pinout, and 16 MB partition layout
- `esphome/` — Ready-to-use **ESPHome** YAML configuration (Home Assistant native API, MQTT, WebUI, OTA)
  - `panda-branch-plus-base.yaml` — Reusable hardware package (all 10 switches, 10 fault sensors, group controls, diagnostics)
  - `panda-branch-plus.yaml` — Top-level device configuration
  - `secrets.yaml.example` — Credentials template
- `firmware/` — Self-contained custom **ESP-IDF** (v5.3+) firmware (no external component dependencies):
  - `main/board_pins.h` — GPIO pin definitions
  - `main/power_ctrl.c/.h` — 10-channel power control & active-low fault monitoring
  - `main/wifi_mgr.c/.h` — Wi-Fi AP+STA manager, network scanner, and NVS persistence
  - `main/web_server.c/.h` — Single-page WebUI (Power Outputs, Wi-Fi setup/scan, OTA upload, Reboot/Factory Reset), REST API, and real-time WebSocket (`/ws`)

## Connecting & Backing Up Flash

The board has an extra **USB-C port on its long edge**, near the ESP32-S3 module, that is not one of the 5V outputs. It connects to UART0 through a CH340K USB-to-serial chip (`1A86:7522`), so there is no need to solder. `esptool` can reset the chip through it, so no BOOT button is needed either.

> **macOS:** The built-in driver does not support this chip. Install [WCH's CH34x driver](https://github.com/WCHSoftGroup/ch34xser_macos) and approve it in **System Settings > General > Login Items & Extensions > Driver Extensions**. The port then appears as `/dev/cu.wchusbserial*`.

Disconnect everything from the power outputs first, since each `esptool` command restarts the board. Adjust the port as needed:

```bash
# 1. Check the connection (should report ESP32-S3 and 16MB)
esptool --chip esp32s3 --port /dev/ttyUSB0 flash-id

# 2. Back up the full 16 MB flash
esptool --chip esp32s3 --port /dev/ttyUSB0 -b 230400 read-flash 0x0 0x1000000 flash_backup_16mb.bin

# 3. Check the backup against the device
esptool --chip esp32s3 --port /dev/ttyUSB0 -b 230400 verify-flash 0x0 flash_backup_16mb.bin
```

The file should be exactly 16,777,216 bytes.

If the backup stops partway with an error such as `Invalid head of packet`, read it in 1 MB pieces instead. Failed pieces are retried, so one glitch does not restart the whole read (bash or zsh):

```bash
for i in {0..15}; do
  until esptool --chip esp32s3 --port /dev/ttyUSB0 -b 230400 --after no-reset \
    read-flash $((i * 1048576)) 1048576 part-$(printf %02d $i).bin; do sleep 2; done
done
cat part-*.bin > flash_backup_16mb.bin
```

Then run step 3 to check it.

These are `esptool` v5 command names. Older versions use `esptool.py` with `flash_id`, `read_flash` and `verify_flash`.

> **Important:** Keep the backup private. It can contain your Wi-Fi password and printer access code. Back up each device separately.

## Option 1: Flashing with ESPHome (Recommended for Home Assistant)

```bash
# 1. Back up flash first (16 MB flash, over UART0)
esptool.py --chip esp32s3 --port /dev/ttyUSB0 -b 460800 read_flash 0x0 0x1000000 flash_backup_16mb.bin

# 2. Configure secrets and flash
cp esphome/secrets.yaml.example esphome/secrets.yaml
# Edit esphome/secrets.yaml with your Wi-Fi / API / OTA credentials
esphome run esphome/panda-branch-plus.yaml
```

## Option 2: Building & Flashing Custom ESP-IDF Firmware (v5.3+)

```bash
# 1. Back up flash first (16 MB flash, adjust --port as needed)
esptool.py --chip esp32s3 --port /dev/ttyUSB0 -b 460800 read_flash 0x0 0x1000000 flash_backup_16mb.bin

# 2. Build and flash custom firmware
cd firmware
idf.py set-target esp32s3
idf.py build
idf.py -p /dev/ttyUSB0 flash monitor
```

### Building with PlatformIO

The same firmware also builds with [PlatformIO](https://platformio.org/). In VS Code, open the `firmware` folder (not the repository root), since that is where `platformio.ini` is.

> **Important:** Back up your flash (step 1 above) before the first upload. Uploading and monitoring go through **UART0**, not the native USB pins.

```bash
cd firmware

# Build
pio run

# Upload and open the serial monitor (adjust the port as needed)
pio run -t upload --upload-port /dev/ttyUSB0
pio device monitor -p /dev/ttyUSB0
```

### Default Credentials & Endpoints (ESP-IDF Firmware)
- **Fallback Wi-Fi AP**: `Panda_Branch_Plus_<MAC>` / `987654321` (`http://192.168.254.1`)
- **WebUI**: `http://<device-ip>/`
- **WebSocket**: `ws://<device-ip>/ws`
- **REST API**:
  - `GET /api/status` — JSON status of all 10 ports (state + fault) and Wi-Fi state
  - `POST /api/port` — `{"type":"usb"|"mx24v","id":1..5,"on":0|1}`
- **OTA Update**: `POST /ota` with raw `.bin` firmware body

## Disclaimer

- **Trademarks & Intellectual Property**: BIQU, BIGTREETECH, and Panda Branch / Panda Branch Plus are trademarks and property of BIQU / BIGTREETECH. Espressif, ESP32, ESP32-S3, and ESP-IDF are trademarks of Espressif Systems. ESPHome, Home Assistant, and all other third-party product or project names mentioned remain the intellectual property of their respective owners.
- **No Affiliation**: This is an independent, unofficial open-source project and is not affiliated with, endorsed by, or sponsored by BIQU / BIGTREETECH.
- **Educational & Non-Commercial Use**: This software was created strictly for educational, hobbyist, and personal use and is not intended to be sold or distributed commercially.
- **Use at Your Own Risk**: This firmware and documentation are provided "as is", without warranty of any kind. Flashing custom firmware may void your hardware warranty, and switching 5 V / 24 V power rails or connected 3D printer accessories carries inherent electrical and safety risks. Always verify your wiring and monitor your hardware during operation — the authors assume no liability for any damage, injury, or data loss resulting from the use of this project.
