# System Overview

Motologger is a modular motorcycle telemetry system built around an ESP32-S3 mainboard.

## Goals

- Log motorcycle motion and sensor data
- Support modular CAN-connected sensor boards
- Store data locally on a microSD card
- Keep the system independent from factory motorcycle electronics
- Provide a foundation for future display/HUD features

## System Block Diagram

```text
Motorcycle Battery
        |
        v
Motologger Mainboard
        |
        +-- ESP32-S3
        +-- microSD Card
        +-- CAN Transceiver
        +-- USB-C Debug/Programming
        |
        +-- CAN Bus
              |
              +-- IMU Module
              +-- GPS Module
              +-- Future Sensor Modules