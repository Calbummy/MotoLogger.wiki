# Testing Checklist

## Power Tests

- [ ] USB-only power test
- [ ] Battery-input-only power test
- [ ] Backfeed protection test
- [ ] Reverse polarity protection test
- [ ] TVS path visual/continuity check
- [ ] Regulator thermal check

## Firmware Tests

- [ ] Serial boot message
- [ ] SD mount
- [ ] CSV write
- [ ] CAN RX
- [ ] CAN TX
- [ ] Raw CAN logging
- [ ] Decoded packet logging

## Environmental / Abuse Tests

- [ ] Sudden power loss during SD write
- [ ] Vibration check
- [ ] Bike idle test
- [ ] Short ride test
- [ ] Full ride test

## Data Validation

- [ ] CSV opens on computer
- [ ] Timestamps are monotonic
- [ ] CAN IDs decode correctly
- [ ] IMU data looks physically reasonable
- [ ] GPS data looks physically reasonable