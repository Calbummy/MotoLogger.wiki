# Firmware Architecture

## Target

- ESP-IDF
- C
- ESP32-S3

## Planned Module Layout

```text
main/
├── main.c
├── config.h
├── can_bus.c
├── can_bus.h
├── sd_logger.c
├── sd_logger.h
├── sensor_packets.c
├── sensor_packets.h
├── system_time.c
└── system_time.h