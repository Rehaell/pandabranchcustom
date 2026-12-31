# Panda Branch Plus — Hardware Reference

Hardware specifications, GPIO pinout, and flash layout for the **BIQU / BIGTREETECH Panda Branch Plus**.

---

## 1. MCU & Memory Specifications

| Field | Value |
| --- | --- |
| **Target MCU** | ESP32-S3 (`Xtensa LX7` dual-core, N16R8 class) |
| **Flash** | 16 MB (`DIO` mode, `80 MHz`) |
| **PSRAM** | 8 MB Octal (`OPI`) PSRAM (`80 MHz`; GPIO 33–37 reserved for PSRAM) |
| **Console / Flashing** | UART0 (`GPIO 43` / `GPIO 44`), available on the extra USB-C port on the long edge through a CH340K (`1A86:7522`). Note: `GPIO 19` is used by **5V-OUT 3**, so native USB D-/D+ (`GPIO 19`/`GPIO 20`) is unavailable during normal operation. |

### 16 MB Partition Layout

| Name | Type | SubType | Offset | Size |
| --- | --- | --- | --- | --- |
| `nvs` | `data` | `nvs` | `0x00009000` | `0x00005000` (20 KB) |
| `otadata` | `data` | `ota` | `0x0000E000` | `0x00002000` (8 KB) |
| `app0` | `app` | `ota_0` | `0x00010000` | `0x00480000` (4608 KB) |
| `app1` | `app` | `ota_1` | `0x00490000` | `0x00480000` (4608 KB) |
| `spiffs` | `data` | `spiffs` | `0x00910000` | `0x006E0000` (7040 KB) |
| `coredump` | `data` | `coredump` | `0x00FF0000` | `0x00010000` (64 KB) |

---

## 2. GPIO Pinout

All 10 power outputs and their fault indicators are connected directly to ESP32-S3 GPIOs.

### 5V Type-C Outputs

| Channel | Rating | Enable GPIO | Enable Polarity | Fault GPIO | Fault Polarity | Default State |
| --- | --- | --- | --- | --- | --- | --- |
| **5V-OUT 1** | 5 V / 1.5 A | **GPIO 16** | Active-High (`1` = ON) | **GPIO 15** | Active-Low (`0` = FAULT) | ON (`1`) |
| **5V-OUT 2** | 5 V / 1.5 A | **GPIO 18** | Active-High (`1` = ON) | **GPIO 17** | Active-Low (`0` = FAULT) | ON (`1`) |
| **5V-OUT 3** | 5 V / 1.5 A | **GPIO 19** | Active-High (`1` = ON) | **GPIO 8** | Active-Low (`0` = FAULT) | ON (`1`) |
| **5V-OUT 4** | 5 V / 1.5 A | **GPIO 4** | Active-High (`1` = ON) | **GPIO 5** | Active-Low (`0` = FAULT) | ON (`1`) |
| **5V-OUT 5** | 5 V / 5.0 A | **GPIO 7** | Active-High (`1` = ON) | **GPIO 6** | Active-Low (`0` = FAULT) | ON (`1`) |

### 24V MX3.0 Outputs

Each 24 V channel is driven by a **Texas Instruments `TPS1H100A-Q1`** (`TPS1H100AQPWPRQ1`, marking `1H100AQ`, HTSSOP-14) — a 40 V, 100 mΩ single-channel smart high-side power switch with programmable current limiting (~2 A), active-high `IN` enable, and an open-drain active-low `ST` fault output.

| Channel | Rating | Enable GPIO | Enable Polarity | Fault GPIO | Fault Polarity | Default State |
| --- | --- | --- | --- | --- | --- | --- |
| **24V-OUT 1** | 24 V / 2.0 A | **GPIO 13** | Active-High (`1` = ON) | **GPIO 14** | Active-Low (`0` = FAULT) | ON (`1`) |
| **24V-OUT 2** | 24 V / 2.0 A | **GPIO 21** | Active-High (`1` = ON) | **GPIO 41** | Active-Low (`0` = FAULT) | ON (`1`) |
| **24V-OUT 3** | 24 V / 2.0 A | **GPIO 48** | Active-High (`1` = ON) | **GPIO 39** | Active-Low (`0` = FAULT) | ON (`1`) |
| **24V-OUT 4** | 24 V / 2.0 A | **GPIO 47** | Active-High (`1` = ON) | **GPIO 38** | Active-Low (`0` = FAULT) | ON (`1`) |
| **24V-OUT 5** | 24 V / 2.0 A | **GPIO 42** | Active-High (`1` = ON) | **GPIO 40** | Active-Low (`0` = FAULT) | ON (`1`) |

### Fault Pin Behavior Notes
- Enable internal pull-ups on the fault input GPIOs (especially `GPIO 14, 38, 39, 40, 41`, which also switches `GPIO 39–42` from JTAG to GPIO mode).
- On the `TPS1H100A-Q1` channels (all five 24 V MX3.0 ports) and `5V-OUT 5`, the fault pin reads `LOW` while the channel is switched `OFF`. Mask fault reporting whenever a port is turned `OFF`, and apply a ~500 ms settle window after toggling a port `ON`.
