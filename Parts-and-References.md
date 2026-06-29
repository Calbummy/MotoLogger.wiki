# Parts and References

## Main Components

| Component | Part | Notes |
|---|---|---|
| MCU | ESP32-S3-WROOM | Main controller |
| CAN Transceiver | SN65HVD230 | 3.3 V CAN transceiver |
| Storage | microSD socket | SPI mode |
| USB ESD | USBLC6-2SC6 | USB D+/D− protection |
| CAN Termination | 120 Ω THT resistor | Removable |
| Input Fuse | TBD | Battery input protection |
| TVS Diode | TBD | Motorcycle input transient protection |
| 12 V to 5 V Regulator | TBD | Main buck converter |
| 5 V to 3.3 V Regulator | TBD | Logic rail |

## Reference Documents

- ESP32-S3 datasheet
- ESP32-S3 hardware design guidelines
- SN65HVD230 datasheet
- USBLC6-2SC6 datasheet
- microSD physical layer reference
- CAN bus physical layer notes