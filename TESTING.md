# REPEADO — Test Record Template

Use this document to record physical tests. Do not enter estimated values as measured results.

## Test setup

- Firmware version:
- ESP32 board/module:
- Arduino-ESP32 Core:
- Router plan / tested line rate:
- Client device:
- Speed-test application or service:
- Test server:
- Approximate distance and placement:
- Other active clients:

## Results

| Run | Download (Mbps) | Upload (Mbps) | Latency (ms) | Packet loss (%) |
|---:|---:|---:|---:|---:|
| 1 | | | | |
| 2 | | | | |
| 3 | | | | |
| Median | | | | |

## Diagnostics

- ESP32 RSSI:
- Free heap:
- Minimum free heap:
- Largest free block:
- Queue maximum / average:
- Queue overflows:
- Expired packets:
- TCP retransmission indicator:
- Wi-Fi disconnect count:

## Test conditions

Record whether the client was connected directly to the router or to the REPEADO access point. Keep the client, router, server, and device placement consistent between comparison runs.

## Outcome

- [ ] Arduino-ESP32 Core compilation completed
- [ ] Firmware flashed successfully
- [ ] LED state transitions verified
- [ ] BOOT hold reset verified
- [ ] Internet loss and recovery verified
- [ ] Three speed tests completed
- [ ] Sustained traffic test completed
- [ ] Multi-client test completed

Notes:
