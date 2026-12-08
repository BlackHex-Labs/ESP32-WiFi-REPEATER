# REPEADO V3 — Changelog

## V3.00.00 — Resource Optimisation and Dual-LED Status System

Documented changes from the V2.00.00 Phase 2 baseline:

- Removed the TFT display implementation and its associated display libraries, themes, fonts, and rendering code.
- Added a non-blocking dual-LED status controller.
- Added a non-blocking BOOT-button hold detector for the 1.5-second reset action.
- Added WAN connectivity probing and setup-portal session tracking.
- Added periodic heap and fragmentation diagnostics.
- Preserved the Phase 2 NAPT engine according to the supplied engineering report.

The supplied report states that host-based regression tests passed. Arduino-ESP32 Core 2.0.14 compilation and physical ESP32 throughput validation were still pending in that report.

## V3.00.01 — Network Performance Engineering

The supplied engineering report describes these changes:

- Strict FIFO handling when transmission returns `ERR_MEM`.
- Separate bounded queues for ACK and data traffic in both directions.
- Time-bounded retry and queue-age expiration.
- Expanded TCP ACK classification.
- Deferred-queue wakeup improvements.
- Additional forwarding and queue diagnostics.

The report states that host-based tests passed, while physical ESP32 speed tests and final Arduino toolchain compilation remained pending.

**Important:** This changelog records the supplied engineering reports. It is not independent proof that the firmware has passed physical hardware validation.
