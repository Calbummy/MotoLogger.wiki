# USB and Programming

## USB-C Interface

The mainboard uses USB-C for:

- ESP32-S3 programming
- Serial debug output
- Bench power input during development

## Required USB-C Device Connections

- CC1 pulldown to GND
- CC2 pulldown to GND
- D+ to ESP32 USB D+
- D− to ESP32 USB D−
- VBUS to `USB_5V_RAW`
- Shield/ground handled intentionally

## ESD Protection

USB data lines are protected using a USB ESD protection device.

Current planned part:

- USBLC6-2SC6 or equivalent

## USBLC6 Wiring

| USBLC6 Pin | Connection |
|---:|---|
| 1 | Connector-side D+ |
| 6 | ESP32-side D+ |
| 3 | Connector-side D− |
| 4 | ESP32-side D− |
| 2 | GND |
| 5 | USB_5V_RAW |

## Programming Checklist

- [ ] USB device enumerates
- [ ] ESP32-S3 enters bootloader
- [ ] Firmware flashes successfully
- [ ] Serial monitor works
- [ ] Reset button works
- [ ] Boot button works