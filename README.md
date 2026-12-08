# REPEADO V3 | BLACKHEX LABS

**Real Things, Real Needs.**

REPEADO is a Wi-Fi repeater project built around the ESP32 platform. This repository is a documentation-only companion for the project. The web flasher is hosted separately, and firmware binaries are intentionally not included here.

## Official Links

- **Live Web Flasher:** https://repeado-v-3.blackhexlabs.workers.dev
- **Instagram:** https://www.instagram.com/blackhex_labs/
- **YouTube:** https://youtube.com/@blackhexlabs-n7s

## Project Overview

REPEADO uses an ESP32 to connect to an existing 2.4 GHz Wi-Fi router and provide a separate Wi-Fi access point for client devices.

The V3 design removes the TFT display to reduce firmware and peripheral overhead. It uses status LEDs and a BOOT-button hold action instead of a display interface.

## Target Hardware

- ESP32 DevKit V1
- ESP32-WROOM-32 module
- ESP32 single 2.4 GHz Wi-Fi radio
- Arduino-ESP32 Core 2.0.14
- Arduino IDE board target: **ESP32 Dev Module**
- CPU frequency: **240 MHz**

**ESP32-WROOM-32U note:** The documented primary target is the ESP32 DevKit V1 with ESP32-WROOM-32. A WROOM-32U-based board may require an external antenna and must have a compatible board layout and pin mapping. It has not been independently validated as a supported REPEADO hardware configuration.

## V3 Dual-LED Status Behaviour

The documented external LED connections are:

| LED | GPIO | Connection |
|---|---:|---|
| Red | GPIO 26 | Active-HIGH, through a 220–470 Ω resistor to GND |
| Blue | GPIO 27 | Active-HIGH, through a 220–470 Ω resistor to GND |
| Onboard blue | GPIO 2 | Synchronized with external blue LED |

The standard ESP32 DevKit V1 onboard red power indicator is generally connected to the power rail and is not software-controllable.

### Status sequence

1. **Initial startup (0–10 seconds):** Red LED blinks slowly; blue is off.
2. **Startup completion (10–16 seconds):** Red and blue blink rapidly together.
3. **No internet:** Red remains on; blue is off. The access point can remain available.
4. **Internet verified:** Blue remains on; red is off.
5. **Setup portal active:** Red and blue remain on together while a valid portal session is active.

The setup indication is based on portal activity, not merely a device associating with the ESP32 access point.

## BOOT Button

Holding the BOOT button for approximately **1.5 seconds** triggers the documented reset action. The LED sequence restarts with the slow red startup indication.

## Performance and Hardware Limitations

REPEADO uses a single-radio ESP32-WROOM-32 platform. The same 2.4 GHz radio must receive and retransmit traffic, so repeater throughput is constrained by shared wireless airtime, interference, signal quality, protocol overhead, and the ESP32 Wi-Fi implementation.

A **50 Mbps** figure should be treated only as an aspirational or conditional upper target, not a guaranteed real-world throughput specification. Actual performance must be measured on the specific hardware and network.

For a meaningful comparison:
- Use the same client device and speed-test server.
- Keep the client and ESP32 in fixed positions.
- Run at least three tests and compare the median.
- Record download, upload, latency, packet loss, RSSI, and firmware diagnostics.
- Compare against a direct-router test taken under the same conditions.

## Validation Status

Host-side regression tests and physical-hardware tests are different forms of evidence. A passing host test does not prove real ESP32 throughput or radio stability.

Record actual Arduino-ESP32 Core 2.0.14 compilation results and physical-device measurements before describing them as verified. Do not treat pending hardware tests as completed.

## Repository Scope

This repository contains project documentation only.

It intentionally does **not** contain:
- Web flasher source code or website files
- HTML, CSS, JavaScript, or frontend build output
- Firmware binaries (`.bin`)
- ELF or MAP build files
- Firmware ZIP archives
- Generated website assets

Use the separately hosted web flasher linked above.

## About BLACKHEX LABS

BLACKHEX LABS focuses on robotics, embedded systems, IoT, Arduino and ESP32 projects, and custom firmware development. The aim is to help makers turn practical ideas into working technical projects, from project development to firmware-level work.

People can contact BLACKHEX LABS through its official Instagram page to discuss project ideas and development requirements.

- Instagram: https://www.instagram.com/blackhex_labs/
- YouTube: https://youtube.com/@blackhexlabs-n7s

---

**BLACKHEX LABS — Real Things, Real Needs.**
