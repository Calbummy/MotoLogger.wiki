# Rev A Mainboard

## Purpose

Rev A is the first physical prototype of the Motologger mainboard.

The goal is not final production quality. The goal is to validate:

- Power input protection
- Regulator behavior
- ESP32-S3 boot and programming
- USB-C debug interface
- microSD card logging
- CAN communication
- Basic sensor module support

## Major Design Choices

| Area | Choice |
|---|---|
| MCU | ESP32-S3 |
| CAN Transceiver | SN65HVD230 |
| Storage | microSD over SPI |
| Input Power | Motorcycle 12 V battery |
| USB | USB-C 2.0 device/debug |
| CAN Termination | Removable through-hole 120 Ω resistor |

## Rev A Known Risks

- Motorcycle electrical noise
- SD card corruption during sudden power loss
- USB-C routing/ESD validation
- ESP32 boot strapping validation
- CAN termination configuration
- Thermal behavior of regulators