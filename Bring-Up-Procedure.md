# Bring-Up Procedure

## Before Power

- [ ] Inspect PCB for solder bridges
- [ ] Confirm component orientation
- [ ] Confirm diode orientation
- [ ] Confirm regulator orientation
- [ ] Confirm USB-C connector soldering
- [ ] Confirm ESP32 orientation
- [ ] Confirm no shorts between major rails

## Resistance Checks

Measure before applying power:

| Measurement | Expected |
|---|---|
| VBAT to GND | Not short |
| 5V_CLEAN to GND | Not short |
| 3V3 to GND | Not short |
| USB_5V_RAW to GND | Not short |
| CANH to CANL | 120 Ω, 60 Ω, or open depending on termination |

## First Power-On

Use a current-limited bench supply.

- [ ] Set current limit low
- [ ] Apply low input voltage first if possible
- [ ] Increase to nominal 12 V
- [ ] Check current draw
- [ ] Measure 5V_REG_OUT
- [ ] Measure 5V_CLEAN
- [ ] Measure 3V3
- [ ] Check for hot components

## USB Bring-Up

- [ ] Plug in USB
- [ ] Confirm no backfeed issue
- [ ] Confirm ESP32 enumerates
- [ ] Flash basic firmware
- [ ] Confirm serial debug output

## SD Bring-Up

- [ ] Mount SD card
- [ ] Print card info
- [ ] Create test file
- [ ] Write CSV header
- [ ] Verify file on computer

## CAN Bring-Up

- [ ] Confirm CAN transceiver powered
- [ ] Measure CANH/CANL idle
- [ ] Send test frame
- [ ] Receive test frame
- [ ] Log raw CAN frame to SD