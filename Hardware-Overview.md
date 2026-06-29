# Hardware Overview

## Mainboard Features

The Rev A mainboard includes:

- ESP32-S3-WROOM module
- USB-C programming/debug port
- 12 V motorcycle power input
- Fuse protection
- Reverse polarity protection
- TVS surge protection
- 12 V to 5 V regulator
- 5 V to 3.3 V regulator
- USB/main power backfeed protection
- SN65HVD230 CAN transceiver
- Removable 120 Ω CAN termination resistor
- microSD card over SPI
- Test points for bring-up and debugging

## Daughterboard Concept

Sensor boards communicate with the mainboard over CAN.

Planned modules:

- IMU board
- GPS board
- Future wheel speed board
- Future brake pressure board
- Future throttle position board