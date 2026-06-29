# CAN Bus

## CAN Hardware

The mainboard uses an SN65HVD230 3.3 V CAN transceiver connected to the ESP32-S3 TWAI peripheral.

## CAN Bus Features

- CANH/CANL external connector
- SN65HVD230 transceiver
- Removable 120 Ω termination resistor
- CAN ESD protection
- CAN test points

## Termination

The mainboard includes a removable through-hole 120 Ω resistor.

Install the resistor only when the mainboard is acting as an end node on the CAN bus.

Expected resistance:

| Bus State | CANH to CANL |
|---|---:|
| One terminator installed | ~120 Ω |
| Two terminators installed | ~60 Ω |
| No terminator installed | Open/high resistance |

## Test Points

| Test Point | Purpose |
|---|---|
| CANH | Probe CAN high line |
| CANL | Probe CAN low line |
| CAN_TXD | ESP32 to transceiver logic signal |
| CAN_RXD | Transceiver to ESP32 logic signal |
| GND | Scope/DMM reference |