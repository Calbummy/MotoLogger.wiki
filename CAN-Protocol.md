# CAN Protocol

This page defines Motologger CAN message IDs, payload formats, units, and update rates.

## CAN Settings

| Setting | Value |
|---|---|
| Bitrate | TBD |
| Frame Type | Standard 11-bit CAN initially |
| Byte Order | TBD |
| Mainboard Node ID | TBD |

## Proposed ID Ranges

| CAN ID Range | Purpose |
|---|---|
| `0x100 - 0x10F` | IMU packets |
| `0x200 - 0x20F` | GPS packets |
| `0x300 - 0x30F` | Vehicle sensors |
| `0x700 - 0x70F` | Status/diagnostics |

## Example Packets

| CAN ID | Name | Rate | Description |
|---|---|---:|---|
| `0x100` | IMU acceleration | 100–200 Hz | X/Y/Z acceleration |
| `0x101` | IMU gyro | 100–200 Hz | X/Y/Z angular rate |
| `0x102` | IMU orientation | TBD | Lean/pitch/yaw estimate |
| `0x200` | GPS position | 1–10 Hz | Latitude/longitude |
| `0x201` | GPS speed/course | 1–10 Hz | Speed and heading |
| `0x700` | Heartbeat | 1 Hz | Module alive/status |

## Open Questions

- Exact bitrate
- Fixed-point scaling
- Signed integer format
- GPS time synchronization
- Module addressing
- Error/status frame format