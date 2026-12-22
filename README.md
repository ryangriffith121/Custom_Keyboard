# Custom Keyboard PCB

A custom mechanical keyboard PCB built around a **30-pin ESP32 module**, with a **94-key matrix (16 columns x 6 rows)**, a small **ST7789 color display** below the keys, and a **rotary encoder with a push-button**.

> **Status:** work in progress. The schematic is wired and every part has a footprint. PCB layout and firmware are still to come, and nothing has been tested on hardware yet.

## Features

- 94 low-profile Gateron KS-33 switches in a 16 x 6 matrix, with one diode per switch
- 1.14" IPS color display (ST7789, 135 x 240) mounted below the keys
- Rotary encoder with push-button
- 30-pin ESP32 module as the microcontroller
- MCP23017 I2C I/O expander driving the 16 column lines
- Test points for 3.3 V, GND, and the three spare GPIOs

## Hardware

| Part | Notes |
|---|---|
| ESP32 module, 30-pin | Main MCU. 3.3 V logic only. |
| MCP23017 (SOIC-28) | 16-bit I2C expander. Drives the 16 matrix columns. Address 0x20 (A0-A2 tied to GND). |
| Gateron KS-33 switches | 94, low profile. |
| 1N4148 diodes (DO-35) | 94, one per switch. Anode toward the switch / row side, cathode (stripe) toward the column. |
| ST7789 1.14" IPS module | 135 x 240, 8-pin SPI (GND, VCC, SCL, SDA, RES, DC, CS, BLK), 3.3 V. |
| Bourns PEC11R rotary encoder | Quadrature outputs plus push-button. The button needs an `-S` part number, such as PEC11R-4020F-S0024. |
| Resistors | 2 x 2.2 kOhm I2C pull-ups (SDA, SCL), 2 x 10 kOhm encoder pull-ups (A, B). |
| Capacitor | 0.1 uF ceramic, decoupling on the MCP23017 VDD. |

## USB and Bluetooth

The classic ESP32 has no native USB, so its USB port only handles power, programming, and serial. It cannot act as a wired USB keyboard. With this module, the keyboard has to connect to a computer over Bluetooth LE.

## Why an I/O expander?

The design needs 22 matrix lines, 6 display lines, and 3 encoder lines, which is 31 GPIO in total. The 30-pin ESP32 module does not have that many, and some of its pins are input-only or affect booting. Putting the 16 columns on an MCP23017 leaves only two I2C lines in their place, with three GPIOs to spare.

## Pin assignments

### ESP32

| Function | GPIO | Module pin |
|---|---|---|
| ROW 1 | 32 | 10 |
| ROW 2 | 33 | 9 |
| ROW 3 | 25 | 8 |
| ROW 4 | 26 | 7 |
| ROW 5 | 27 | 6 |
| ROW 6 | 14 | 5 |
| Encoder A / B | 34 / 35 | 12 / 11 |
| Encoder button | 13 | 3 |
| Display SCL (SCK) / SDA (MOSI) | 18 / 23 | 24 / 30 |
| Display RES / DC / CS | 16 / 17 / 5 | 21 / 22 / 23 |
| Display backlight (BLK, PWM) | 4 | 20 |
| I2C SDA / SCL (to MCP23017) | 21 / 22 | 26 / 29 |
| Spare, on test points | 19, 36, 39 | 25, 14, 13 |
| Left unconnected | 1, 2, 3, 12, 15 | 28, 19, 27, 4, 18 |

GPIO 1 and 3 are the USB serial port used for uploading code. GPIO 2, 12, and 15 are boot strapping pins.

### MCP23017 (28-pin SOIC)

| Matrix columns | MCP23017 port | Chip pins |
|---|---|---|
| COL #1-#8 | GPA0-GPA7 | 21-28 |
| COL #9-#16 | GPB0-GPB7 | 1-8 |

Other connections: VDD and RESET to 3V3, VSS and A0-A2 to GND, SCL to GPIO 22, SDA to GPIO 21. INTA and INTB are not used.

`ECAD/Keyboard_Teensy40_Pin_Map.xlsx` is the pin map from the earlier Teensy 4.0 version and does not match the current schematic.

## How the matrix scan works

The MCP23017 drives the columns and the ESP32 reads the rows, which use the ESP32's internal pull-ups.

1. All 16 columns idle HIGH.
2. The MCP23017 pulls one column LOW.
3. The ESP32 reads the six rows. A LOW row means the key at that row and column is pressed.
4. The column goes back HIGH and the scan moves to the next one.

A full scan is estimated at about 1.5 ms at 400 kHz I2C.

The columns are driven rather than read because the current MCP23017 datasheet lists GPA7 and GPB7 as output only. The diodes stop current from flowing backward through other pressed keys, which prevents ghost key presses and keeps two column outputs from shorting together.

## Firmware

Firmware is planned for the Arduino toolchain with ESP32 board support. Libraries likely to be used:

- An ST7789 driver such as `TFT_eSPI`, or `Adafruit_ST7789` with `Adafruit_GFX`
- An encoder library with ESP32 support
- An MCP23017 library, or direct register access over `Wire`
- A Bluetooth LE HID keyboard library

The ST7789 135 x 240 panel needs a window offset because the controller's memory is 240 x 320. If an edge of the screen shows a garbage strip, check the width, height, and offset in the driver setup.

## Repository layout

| Path | Contents |
|---|---|
| `ECAD/` | KiCad 10 project. The files are named `Custom_Calculator`, but this is the keyboard design. |
| `ECAD/Keyboard_lib.pretty/` | Custom footprints and symbols |
| `ECAD/lib_models/` | 3D models |

## Notes

- All I/O is 3.3 V only. Keep every connected device at 3.3 V logic.
- GPIO 34 and 35 are input-only and have no internal pull-ups, so the encoder needs its external 10 kOhm resistors.
- GPIO 5 (display CS) is also a boot strapping pin. Do not add a pull-down to it.
- GPIO 16 and 17 are not available on ESP32-WROVER modules, so use a WROOM-based board.
- 30-pin ESP32 boards vary. Check the module's pin labels and row spacing against the footprint before ordering a PCB.
- Verify the display module's pin order against its silkscreen, as vendors differ.
