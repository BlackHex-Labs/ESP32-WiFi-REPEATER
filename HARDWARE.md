# REPEADO — Hardware Notes

## Primary target

- Board: ESP32 DevKit V1
- Module: ESP32-WROOM-32
- Radio: single 2.4 GHz Wi-Fi radio
- Framework: Arduino-ESP32 Core 2.0.14
- Board selection: ESP32 Dev Module
- CPU frequency: 240 MHz

## External status LEDs

| Function | GPIO | Electrical behaviour |
|---|---:|---|
| Red status LED | 26 | Active-HIGH; use a 220–470 Ω series resistor |
| Blue status LED | 27 | Active-HIGH; use a 220–470 Ω series resistor |

Connect each external LED circuit to its assigned GPIO through its series resistor, with the LED circuit returning to GND. Confirm LED polarity before powering the board.

## Onboard LED

The documented onboard blue LED uses GPIO 2 and mirrors the external blue status LED. The standard DevKit V1 red power indicator is normally tied to the 3.3 V rail and cannot be controlled by firmware.

## WROOM-32U

WROOM-32U is an antenna-connector variant, not the primary hardware configuration documented for this project. Confirm the exact development board, antenna connection, and GPIO mapping before use. Do not assume compatibility has been physically tested.
