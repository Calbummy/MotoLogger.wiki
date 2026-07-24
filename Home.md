# Motologger Wiki

Motologger is an ESP32-S3 based motorcycle data logger designed for bikes without a factory ECU or CAN bus.

The system logs data from modular CAN-connected sensor boards, including IMU, GPS, and future vehicle sensors, to a microSD card for post-ride analysis.

## Current Status

Rev A mainboard has been fabricated (via PCBWay) and is currently being hand-assembled. Firmware is largely complete and is being validated against the assembled hardware.

Current focus:

Hand-assembling Rev A mainboard (SMD soldering, ESP32-S3-WROOM module)<br>
Power stage bring-up (12V automotive input, fuse/TVS/Schottky protection, 5V/3.3V regulation)<br>
Validating CAN transceiver and microSD SPI logging against assembled hardware<br>
IMU and GPS sensor module integration (pending mainboard bring-up)<br>

## Quick Links

- [[System Overview|System-Overview]]
- [[Hardware Overview|Hardware-Overview]]
- [[Rev A Motherboard|Rev-A-Motherboard]]
- [[Power System|Power-System]]
- [[CAN Bus|CAN-Bus]]
- [[Firmware Architecture|Firmware-Architecture]]
- [[CAN Protocol|CAN-Protocol]]
- [[Bring-Up Procedure|Bring-Up-Procedure]]
- [[Testing |Testing]]
- [[Roadmap|Roadmap]]
